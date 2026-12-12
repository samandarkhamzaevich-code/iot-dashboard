pipeline {
    agent any
    options { disableConcurrentBuilds(); skipDefaultCheckout() }
    triggers { pollSCM('H/2 * * * *') }   // GitHub'dagi yangi commitlarni avtomatik aniqlaydi
    environment {
        IMAGE_NAME     = 'iot-dashboard'
        CONTAINER_NAME = 'iot-dashboard'
        HOST_PORT      = '5001'
        MQTT_BROKER    = '192.168.232.253'
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Syntax check') {
            steps {
                bat '''
                docker run --rm -e PYTHONPYCACHEPREFIX=/tmp/pycache -v "%WORKSPACE%:/app:ro" -w /app python:3.12-slim sh -c "python -m py_compile sensors.py app.py tests/test_app.py agent/agent.py && echo Syntax OK"
                '''
            }
        }
        stage('Test') {
            steps {
                bat '''
                docker run --rm -e PYTHONPYCACHEPREFIX=/tmp/pycache -v "%WORKSPACE%:/app:ro" -w /app python:3.12-slim sh -c "pip install --no-cache-dir -q pytest -r requirements.txt && python -m pytest -v -p no:cacheprovider"
                '''
            }
        }
        stage('Build') {
            steps {
                bat 'docker build -t %IMAGE_NAME%:%BUILD_NUMBER% -t %IMAGE_NAME%:latest .'
            }
        }
        stage('Deploy') {
            steps {
                bat '''
                docker rm -f %CONTAINER_NAME%
                docker run -d --name %CONTAINER_NAME% --restart unless-stopped -e MQTT_BROKER=%MQTT_BROKER% -e MQTT_PORT=1883 -p 127.0.0.1:%HOST_PORT%:5000 %IMAGE_NAME%:%BUILD_NUMBER%
                '''
            }
        }
        stage('Verify') {
            steps {
                bat '''
                powershell -NoProfile -Command "$ok=$false; for($i=0;$i -lt 10;$i++){ try { $r=Invoke-WebRequest -UseBasicParsing http://127.0.0.1:%HOST_PORT%/api/health; if($r.StatusCode -eq 200){$ok=$true; break} } catch {}; Start-Sleep 2 }; if($ok){ Write-Host 'Health OK'; exit 0 } else { exit 1 }"
                powershell -NoProfile -Command "if((Invoke-WebRequest -UseBasicParsing http://127.0.0.1:%HOST_PORT%/).Content -match 'Live Sensors'){ Write-Host 'Dashboard is up'; exit 0 } else { exit 1 }"
                '''
            }
        }
    }
    post {
        success { echo "Dashboard deployed: http://127.0.0.1:${env.HOST_PORT}" }
        failure {
            echo 'Pipeline failed. Check console output.'
            bat '''
            docker ps -a --filter name=%CONTAINER_NAME%
            docker logs --tail 50 %CONTAINER_NAME%
            exit /b 0
            '''
        }
    }
}
