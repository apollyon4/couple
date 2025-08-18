pipeline {
  agent {
    kubernetes {
      defaultContainer 'python'
      yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: python
    image: python:3.11-slim
    command:
    - cat
    tty: true
'''
    }
  }

  environment {
    VENV = ".venv"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
        sh 'pwd && ls -la'
      }
    }

    stage('Setup venv') {
      steps {
        sh '''
          set -eux
          python3 --version
          python3 -m venv ${VENV}
          . ${VENV}/bin/activate
          pip install -U pip
        '''
      }
    }

    stage('Install deps') {
      steps {
        sh '''
          set -eux
          . ${VENV}/bin/activate
          pip install -r requirements.txt
        '''
      }
    }

    stage('Smoke test') {
      steps {
        sh '''
          set -eux
          . ${VENV}/bin/activate
          # 서버 백그라운드 기동
          uvicorn app:app --host 127.0.0.1 --port 8000 >/tmp/app.log 2>&1 & echo $! > uvicorn.pid

          # 기동 대기 및 헬스체크 (curl 없이 Python 표준 라이브러리 사용)
          python3 - << 'PY'
import sys, time, urllib.request
base = 'http://127.0.0.1:8000'
for _ in range(60):
    try:
        urllib.request.urlopen(base + '/api/questions', timeout=1)
        break
    except Exception:
        time.sleep(0.5)
else:
    print('Server failed to start')
    sys.exit(1)

# 엔드포인트 확인
for path in ['/', '/api/questions', '/api/questions/1']:
    with urllib.request.urlopen(base + path, timeout=3) as resp:
        if resp.status != 200:
            print(f'Unexpected status for {path}:', resp.status)
            sys.exit(1)
print('Smoke test OK')
PY
        '''
      }
    }
  }

  post {
    always {
      sh '''
        set +e
        if [ -f uvicorn.pid ]; then kill $(cat uvicorn.pid); fi
      '''
      archiveArtifacts artifacts: 'README.md,requirements.txt,app.py,index.html', onlyIfSuccessful: true
    }
  }
} 