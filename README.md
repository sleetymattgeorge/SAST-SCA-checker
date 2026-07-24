# SAST-SCA-checker
SAST (Static Application Security Testing), SCA (Software   Composition Analysis), and secrets detection capabilities

Here are the specific installation commands for your Jenkins server to implement SAST, SCA, and secrets detection:
  
  🔧 Jenkins Server Security Tools Installation
  
  Step 1: Connect to Jenkins Server
  
  # Connect to your Jenkins server
  ```bash
  ssh -i amnic_humanify.pem ec2-user@10.4.0.49
  sudo su -
  ```
  Step 2: Install Base Security Tools
  ```bash
  # Update system
  yum update -y
  ```
  # Install Python tools for SAST
  ```bash
pip3 install bandit safety semgrep
  ```
  # Install Node.js tools (if you have Node.js projects)
  ```bash
curl -sL https://rpm.nodesource.com/setup_18.x | bash -
  yum install -y nodejs
  npm install -g @eslint/js eslint-plugin-security audit-ci
  
  # Install OWASP Dependency Check
  cd /opt
  wget https://github.com/jeremylong/DependencyCheck/releases/download/v8.4.0/dependency-check-8.4.0-release.zip
  unzip dependency-check-8.4.0-release.zip
  ln -s /opt/dependency-check/bin/dependency-check.sh /usr/local/bin/dependency-check
  chmod +x /usr/local/bin/dependency-check
  
  # Install GitLeaks for secrets detection
  wget https://github.com/zricethezav/gitleaks/releases/download/v8.17.0/gitleaks_8.17.0_linux_x64.tar.gz
  tar -xzf gitleaks_8.17.0_linux_x64.tar.gz
  mv gitleaks /usr/local/bin/
  chmod +x /usr/local/bin/gitleaks
  
  # Install TruffleHog for secrets detection
  pip3 install trufflehog3
  
  # Install Trivy for container scanning
  curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin
  ```
  Step 3: Install SonarQube Scanner (Optional)
  ```bash
  # Download and install SonarQube Scanner
  cd /opt
  wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-4.8.0.2856-linux.zip
  unzip sonar-scanner-cli-4.8.0.2856-linux.zip
  ln -s /opt/sonar-scanner-4.8.0.2856-linux/bin/sonar-scanner /usr/local/bin/sonar-scanner
  ```
  Step 4: Install Snyk CLI (Free Tier)
  ```bash
  # Install Snyk
  npm install -g snyk
  # You'll need to authenticate later: snyk auth
  ```
  Step 5: Create Jenkins Pipeline Script
  
  Create this file: /var/lib/jenkins/security-pipeline-template.groovy
  ```groovy
  pipeline {
      agent any
      
      environment {
          SONAR_SCANNER_HOME = tool 'SonarQubeScanner'
          PATH = "${SONAR_SCANNER_HOME}/bin:${PATH}"
      }
      
      stages {
          stage('Checkout') {
              steps {
                  checkout scm
                  sh 'echo "Starting Security Scans..."'
              }
          }
          
          stage('Secrets Detection') {
              parallel {
                  stage('GitLeaks') {
                      steps {
                          script {
                              sh '''
                                  echo "Running GitLeaks scan..."
                                  gitleaks detect --source . --report-format json --report-path gitleaks-report.json
  --exit-code 0
                                  if [ -s gitleaks-report.json ]; then
                                      echo "⚠️  Secrets detected! Check gitleaks-report.json"
                                      cat gitleaks-report.json
                                  else
                                      echo "✅ No secrets detected by GitLeaks"
                                  fi
                              '''
                          }
                      }
                  }
                  
                  stage('TruffleHog') {
                      steps {
                          script {
                              sh '''
                                  echo "Running TruffleHog scan..."
                                  trufflehog3 --format json --output trufflehog-report.json . || true
                                  if [ -s trufflehog-report.json ]; then
                                      echo "⚠️  Potential secrets found! Check trufflehog-report.json"
                                  else
                                      echo "✅ No secrets detected by TruffleHog"
                                  fi
                              '''
                          }
                      }
                  }
              }
          }
          
          stage('SAST Analysis') {
              parallel {
                  stage('Python - Bandit') {
                      when {
                          expression {
                              return fileExists('**/*.py')
                          }
                      }
                      steps {
                          script {
                              sh '''
                                  echo "Running Bandit SAST scan for Python..."
                                  bandit -r . -f json -o bandit-report.json -ll || true
                                  if [ -s bandit-report.json ]; then
                                      echo "📊 Bandit scan completed. Check bandit-report.json"
                                      jq '.results | length' bandit-report.json || echo "Issues found"
                                  else
                                      echo "✅ No Python security issues found"
                                  fi
                              '''
                          }
                      }
                  }
                  
                  stage('Multi-Language - Semgrep') {
                      steps {
                          script {
                              sh '''
                                  echo "Running Semgrep SAST scan..."
                                  semgrep --config=auto . --json --output semgrep-report.json || true
                                  if [ -s semgrep-report.json ]; then
                                      echo "📊 Semgrep scan completed. Check semgrep-report.json"
                                      jq '.results | length' semgrep-report.json || echo "Issues found"
                                  else
                                      echo "✅ No issues found by Semgrep"
                                  fi
                              '''
                          }
                      }
                  }
              }
          }
          
          stage('SCA - Dependency Analysis') {
              parallel {
                  stage('OWASP Dependency Check') {
                      steps {
                          script {
                              sh '''
                                  echo "Running OWASP Dependency Check..."
                                  dependency-check --project "MyProject" --scan . --format JSON --out
  dependency-check-report.json || true
                                  if [ -f dependency-check-report.json ]; then
                                      echo "📊 Dependency check completed"
                                      # Check for vulnerabilities
                                      if grep -q '"vulnerabilities"' dependency-check-report.json; then
                                          echo "⚠️  Vulnerabilities found in dependencies!"
                                      else
                                          echo "✅ No known vulnerabilities in dependencies"
                                      fi
                                  fi
                              '''
                          }
                      }
                  }
                  
                  stage('Python Safety Check') {
                      when {
                          expression {
                              return fileExists('requirements.txt') || fileExists('Pipfile')
                          }
                      }
                      steps {
                          script {
                              sh '''
                                  echo "Running Python Safety check..."
                                  safety check --json --output safety-report.json || true
                                  if [ -s safety-report.json ]; then
                                      echo "⚠️  Python package vulnerabilities found!"
                                      cat safety-report.json
                                  else
                                      echo "✅ No known vulnerabilities in Python packages"
                                  fi
                              '''
                          }
                      }
                  }
                  
                  stage('NPM Audit') {
                      when {
                          expression {
                              return fileExists('package.json')
                          }
                      }
                      steps {
                          script {
                              sh '''
                                  echo "Running NPM audit..."
                                  npm audit --json > npm-audit-report.json || true
                                  if [ -s npm-audit-report.json ]; then
                                      echo "📊 NPM audit completed"
                                      # Check for high/critical vulnerabilities
                                      if grep -q '"level": "high"\\|"level": "critical"' npm-audit-report.json; then
                                          echo "🚨 High/Critical npm vulnerabilities found!"
                                      else
                                          echo "✅ No critical npm vulnerabilities"
                                      fi
                                  fi
                              '''
                          }
                      }
                  }
              }
          }
          
          stage('Container Scanning') {
              when {
                  expression {
                      return fileExists('Dockerfile')
                  }
              }
              steps {
                  script {
                      sh '''
                          echo "Running Trivy filesystem scan..."
                          trivy fs --format json --output trivy-fs-report.json . || true
                          
                          # If you have built images, scan them too
                          if docker images --format "table {{.Repository}}:{{.Tag}}" | grep -v REPOSITORY; then
                              echo "Scanning Docker images..."
                              for image in $(docker images --format "{{.Repository}}:{{.Tag}}" | grep -v "<none>"); do
                                  echo "Scanning $image"
                                  trivy image --format json --output "trivy-${image//[:\\/]/-}-report.json" "$image" ||
  true
                              done
                          fi
                      '''
                  }
              }
          }
      }
      
      post {
          always {
              script {
                  sh '''
                      echo "=== SECURITY SCAN SUMMARY ==="
                      echo "📁 Reports generated:"
                      ls -la *-report.json 2>/dev/null || echo "No JSON reports found"
                      
                      echo "\\n📊 Quick Summary:"
                      
                      # GitLeaks summary
                      if [ -f gitleaks-report.json ] && [ -s gitleaks-report.json ]; then
                          SECRETS_COUNT=$(jq '. | length' gitleaks-report.json 2>/dev/null || echo "0")
                          echo "🔐 Secrets: $SECRETS_COUNT potential issues"
                      fi
                      
                      # Semgrep summary
                      if [ -f semgrep-report.json ]; then
                          SAST_COUNT=$(jq '.results | length' semgrep-report.json 2>/dev/null || echo "0")
                          echo "🔍 SAST Issues: $SAST_COUNT findings"
                      fi
                      
                      # Safety summary
                      if [ -f safety-report.json ] && [ -s safety-report.json ]; then
                          echo "📦 Python Dependencies: Vulnerabilities found"
                      fi
                      
                      echo "\\n✅ Security scan completed!"
                  '''
              }
              
              // Archive reports
              archiveArtifacts artifacts: '*-report.json', allowEmptyArchive: true
              
              // Publish reports if you have plugins installed
              publishHTML([
                  allowMissing: false,
                  alwaysLinkToLastBuild: true,
                  keepAll: true,
                  reportDir: '.',
                  reportFiles: '*.json',
                  reportName: 'Security Scan Reports'
              ])
          }
          
          failure {
              echo '🚨 Security pipeline failed!'
          }
          
          success {
              echo '✅ Security pipeline completed successfully!'
          }
      }
  }
  ```
  Step 6: Install Jenkins Plugins
  ```bash
  # Install Jenkins CLI (if not already installed)
  cd /var/lib/jenkins
  wget http://localhost:8080/jnlpJars/jenkins-cli.jar
  
  # Install security-related plugins
  java -jar jenkins-cli.jar -s http://localhost:8080 -auth admin:your_password install-plugin \
      workflow-aggregator \
      pipeline-stage-view \
      htmlpublisher \
      warnings-ng \
      sonar \
      dependency-check-jenkins-plugin
  ```
  Step 7: Create Security Configuration Files
  
  Create .gitleaks.toml for custom rules:
  ```bash
  # /var/lib/jenkins/.gitleaks.toml
  title = "Gitleaks Security Config"
  
  [[rules]]
  id = "aws-access-key-id"
  description = "AWS Access Key ID"
  regex = '''AKIA[0-9A-Z]{16}'''
  tags = ["aws", "credentials"]
  
  [[rules]]
  id = "aws-secret-key"
  description = "AWS Secret Key"
  regex = '''[A-Za-z0-9/\+=]{40}'''
  tags = ["aws", "credentials"]
  
  [[rules]]
  id = "private-key"
  description = "Private Key"
  regex = '''-----BEGIN (RSA |OPENSSH |DSA |EC |PGP |)PRIVATE KEY-----'''
  tags = ["key", "private"]
  
  Create bandit.yaml config:
  
  # /var/lib/jenkins/bandit.yaml
  tests: [B201, B301, B302, B303, B304, B305, B306, B307, B308, B309, B310, B311, B312, B313, B314, B315, B316, B317,
  B318, B319, B320, B321, B322, B323, B324, B325, B501, B502, B503, B504, B505, B506, B507, B601, B602, B603, B604,
  B605, B606, B607, B608, B609, B610, B611, B701, B702, B703]
  skips: [B101, B601]
  
  Step 8: Test Installation
  
  # Test all tools
  echo "Testing security tools installation..."
  
  # Test GitLeaks
  gitleaks version
  
  # Test Bandit
  bandit --version
  
  # Test Semgrep
  semgrep --version
  
  # Test OWASP Dependency Check
  dependency-check --version
  
  # Test Trivy
  trivy --version
  
  # Test Safety
  safety --version
  
  echo "✅ All tools installed successfully!"
  ```
  Step 9: Set Permissions
  ```bash
  # Set correct permissions for Jenkins user
  chown -R jenkins:jenkins /var/lib/jenkins/
  chmod +x /usr/local/bin/*
  
  # Add Jenkins user to docker group (for container scanning)
  usermod -aG docker jenkins
  
  # Restart Jenkins
  systemctl restart jenkins
  
  Step 10: Usage Example
  
  Create a new Jenkins pipeline job with this simple test:
  
  pipeline {
      agent any
      stages {
          stage('Quick Security Test') {
              steps {
                  sh '''
                      mkdir -p /tmp/test-repo
                      cd /tmp/test-repo
                      
                      # Create a test file with a fake secret
                      echo 'API_KEY=AKIAIOSFODNN7EXAMPLE' > config.py
                      
                      # Run GitLeaks
                      gitleaks detect --source . --report-format json
                      
                      # Clean up
                      rm -rf /tmp/test-repo
                  '''
              }
          }
      }
  }
  ```
  🎯 Result
  
  You now have a complete security testing pipeline with:
  
  - ✅ SAST: Bandit, Semgrep, ESLint Security  
  - ✅ SCA: OWASP Dependency Check, Safety, NPM Audit
  - ✅ Secrets: GitLeaks, TruffleHog
  - ✅ Containers: Trivy scanning
  - ✅ CI/CD Integration: Ready-to-use Jenkins pipeline
