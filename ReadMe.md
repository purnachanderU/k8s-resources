Developer → Bitbucket (Git)
                │
                │ webhook (push / PR)
                ▼
           Jenkins Server
           (LDAP auth)
                │
     ┌──────────┼──────────────────────────────┐
     │          │                              │
     ▼          ▼                              ▼
  Build     Publish artifacts              Deploy + Test
 (ng build)   to Nexus                     │
                                           ├─→ GPTS Server (app runtime / web server)
                                           ├─→ Test DB Server
                                           └─→ QA MQ Server


##################################################################################################
| Component | Role in the pipeline | Typical connection |
| --- | --- | --- |
| Bitbucket | Source of truth (Angular code) | Webhook → Jenkins |
| Jenkins | Orchestrator (build, test, publish, deploy) | Central brain |
| LDAP | Authentication & authorization for Jenkins (and optionally the app) | Jenkins security realm |
| Nexus | Artifact repository (npm packages, build outputs, Docker images if used later) | Jenkins → Nexus |
| GPTS Server | Target runtime / web server where the Angular app is served | Jenkins deploys here (SSH / agent / Ansible / etc.) |
| Test DB Server | Database used by integration / end-to-end tests | Jenkins / app connects during test stage |
| QA MQ Server | Message queue used by the application in QA (ActiveMQ / RabbitMQ / etc.) | App + tests connect to it |

########################################################################################################################################33
pipeline {
    agent any   // or a node with Node.js matching your old Angular version

    environment {
        // credentials stored in Jenkins (LDAP users can be mapped)
        NEXUS_CREDS   = credentials('nexus-credentials')
        DEPLOY_CREDS  = credentials('gpts-ssh-key')   // or username/password
        // etc.
    }

    stages {
        stage('Checkout') {
            steps {
                // Bitbucket webhook triggers this
                checkout scm
            }
        }

        stage('Install & Build') {
            steps {
                sh '''
                    npm ci --legacy-peer-deps   # important for old Angular
                    npm run lint || true
                    ng build --prod --output-path=dist
                    # or npm run build if that is what the old project uses
                '''
            }
        }

        stage('Unit Tests') {
            steps {
                sh 'npm test -- --watch=false --browsers=ChromeHeadless'
            }
            post {
                always {
                    junit '**/karma-results/**/*.xml'   // or whatever your old Karma config produces
                }
            }
        }

        stage('Publish to Nexus') {
            steps {
                // Example for npm registry on Nexus
                sh '''
                    npm publish --registry=https://your-nexus/repository/npm-hosted/ \
                                --//your-nexus/repository/npm-hosted/:_authToken=$NEXUS_CREDS
                    # Or just archive the dist/ folder as a raw artifact / zip
                '''
            }
        }

        stage('Deploy to GPTS (QA)') {
            steps {
                // Simple SSH example – replace with your real method
                sh '''
                    scp -r dist/* user@gpts-server:/var/www/angular-app/
                    ssh user@gpts-server "systemctl reload nginx"   # or whatever serves the app
                '''
            }
        }

        stage('Integration / Smoke Tests') {
            steps {
                // Tests that hit Test DB + QA MQ
                sh '''
                    # e2e or integration suite
                    npm run e2e:qa
                    # or a separate Python/Java test job that uses the MQ and DB
                '''
            }
        }
    }

    post {
        success {
            // optional: notify via email / Slack / MQ message
        }
        failure {
            // optional
        }
    }
}

###########################################################################################################################3

Step-by-step configuration from scratch
Bitbucket → Jenkins
In Bitbucket repository → Settings → Webhooks → Add webhook
URL: https://your-jenkins/bitbucket-hook/ (or the generic Git webhook)
Triggers: Repository push + Pull request created/updated.
In Jenkins: Install Bitbucket / Git / Bitbucket Branch Source plugins.
Create a Multibranch Pipeline or Pipeline job that points to the Bitbucket repo. Use a credential (SSH key or App Password).

LDAP integration in Jenkins
Manage Jenkins → Security → Security Realm → LDAP.
Point to your LDAP server, set User Search Base, Group Search Base, etc.
Authorization: Matrix-based or Role-based strategy so only certain LDAP groups can run/deploy jobs.

Nexus
Create a hosted npm repository (or raw repository if you just want the dist zip).
Create a service account.
In Jenkins: add username/password or token as a credential.
Use npm config set registry or the --registry flag in the pipeline (see above).

Node.js / Angular build environment
Because the app is ~6 years old, pin the Node version (Node 10/12/14 depending on the Angular version).
Use Jenkins NodeJS plugin or a Docker agent with the correct Node image.
Prefer npm ci + --legacy-peer-deps to avoid modern npm strictness issues.

Deployment to GPTS Server
Preferred: Jenkins SSH Agent plugin + private key.
Alternatives: Ansible playbook, rsync, or if GPTS has an API/agent, use that.
Make the deploy stage idempotent and ideally blue/green or at least with a quick rollback (keep previous dist folder).

Test DB + QA MQ
Store connection strings / credentials in Jenkins Credentials (or in a secrets manager).
Inject them as environment variables only in the test stages.
Integration tests should be able to publish/consume messages on the QA MQ and read/write the Test DB.

Security & best practices
Never put passwords in the Jenkinsfile. Always use Jenkins Credentials.
Restrict who can trigger production-like deploys (use LDAP groups + pipeline when conditions or input steps).
Keep build agents isolated; do not run builds as root on the GPTS server.

#############################################################################################
┌─────────────┐
│  Developers │
└──────┬──────┘
       │ git push
       ▼
┌──────────────────┐     webhook      ┌────────────────────┐
│    Bitbucket     │ ───────────────► │     Jenkins        │
│  (Angular repo)  │                  │  (LDAP auth)       │
└──────────────────┘                  └─────────┬──────────┘
                                                │
                     ┌──────────────────────────┼──────────────────────────┐
                     │                          │                          │
                     ▼                          ▼                          ▼
              ┌─────────────┐            ┌─────────────┐            ┌─────────────┐
              │   Build     │            │   Nexus     │            │ Deploy +    │
              │ ng build +  │───────────►│  artifacts  │            │ Test stage  │
              │ unit tests  │            └─────────────┘            └──────┬──────┘
              └─────────────┘                                               │
                                                                            │
                                                     ┌──────────────────────┼──────────────────────┐
                                                     ▼                      ▼                      ▼
                                              ┌─────────────┐        ┌─────────────┐        ┌─────────────┐
                                              │ GPTS Server │        │  Test DB    │        │  QA MQ      │
                                              │ (app host)  │        │  Server     │        │  Server     │
                                              └─────────────┘        └─────────────┘        └─────────────┘


###############################################################################################################
┌─────────────┐
│  Developers │
└──────┬──────┘
       │ git push
       ▼
┌──────────────────┐     webhook      ┌────────────────────┐
│    Bitbucket     │ ───────────────► │     Jenkins        │
│  (Angular repo)  │                  │  (LDAP auth)       │
└──────────────────┘                  └─────────┬──────────┘
                                                │
                     ┌──────────────────────────┼──────────────────────────┐
                     │                          │                          │
                     ▼                          ▼                          ▼
              ┌─────────────┐            ┌─────────────┐            ┌─────────────┐
              │   Build     │            │   Nexus     │            │ Deploy +    │
              │ ng build +  │───────────►│  artifacts  │            │ Test stage  │
              │ unit tests  │            └─────────────┘            └──────┬──────┘
              └─────────────┘                                               │
                                                                            │
                                                     ┌──────────────────────┼──────────────────────┐
                                                     ▼                      ▼                      ▼
                                              ┌─────────────┐        ┌─────────────┐        ┌─────────────┐
                                              │ GPTS Server │        │  Test DB    │        │  QA MQ      │
                                              │ (app host)  │        │  Server     │        │  Server     │
                                              └─────────────┘        └─────────────┘        └─────────────┘



#############################################################################################
Developer
   │ git push
   ▼
Bitbucket  ──webhook──►  Jenkins (LDAP auth)
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
          ▼                 ▼                 ▼
     Build Angular     Build Docker      Publish
     (ng build)        image + push      artifacts
          │                 │                 │
          │                 ▼                 │
          │            Nexus (Docker        │
          │            registry + npm)      │
          │                 │                 │
          └─────────────────┼─────────────────┘
                            │
                            ▼
                   Deploy to GPTS
                   (container host)
                            │
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
         GPTS host     Test DB       ActiveMQ
         (containers)  Server        (QA MQ)
#############################################################################





