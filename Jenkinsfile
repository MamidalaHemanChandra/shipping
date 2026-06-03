@Library('jenkins-shared-library') _

def configMap = [
    project  : "roboshop",
    component: "shipping"
]

if (env.BRANCH_NAME != 'main') {
    echo "Not main branch, continuing pipeline..."
    java(configMap)
} else {
    echo "Main branch detected, stopping pipeline..."
    currentBuild.result = 'ABORTED'
    error("Pipeline stopped because branch is main")
}