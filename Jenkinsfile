pipeline {
    agent any  // 允许在任何可用的代理上执行

    stages {
        // 阶段 1: 拉取代码 (Jenkins会自动完成)
        stage('Checkout Code') {
            steps {
                echo '🚀 开始拉取代码...'
                // 不需要写git命令，Jenkins会根据你的仓库配置自动拉取
            }
        }

        // 阶段 2: 验证环境
        stage('Verify Environment') {
            steps {
                echo '🔧 检查Python环境...'
                sh 'which python3'  // 显示python3的安装路径
                sh 'python3 --version'  // 显示Python版本
            }
        }

        // 阶段 3: 运行你的 Python 脚本 (核心步骤)
        stage('Run A.py') {
            steps {
                echo '▶️  开始执行 A.py ...'
                // 使用绝对路径或直接运行，确保在正确的目录下
                sh 'python3 A.py'
            }
        }
    }

    post {
        always {
            echo '📄 流水线执行完毕。'
        }
        success {
            echo '✅ 成功！你应该在控制台输出中看到了 "hello world"。'
        }
        failure {
            echo '❌ 执行失败，请检查上方错误日志。'
        }
    }
}
