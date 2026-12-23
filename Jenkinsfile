pipeline{
  agents any
  {
  stages{
    stage("1.Checkout"){
      steps{
        checkout scm
      }
    }
    stage("2.Check"){
      steps{
        echo "Run checks "
        bat "javac Main.java"
      }
    }
    stage("3.Test the app"){
    steps{
      echo "Testing the Main"
      bat "java Main"
    }
    }
    stage("Run the app " ){
      steps{
        echo "Running the app"
        bat 'java "C:\Program Files (x86)\Common Files\Oracle\Java\java8path\java.exe"'
      }
    }
  }
    post{
      successful{
        echo "The exp was succesful"
      }
      failure{
        echo "Something is wrong"
      }
    }
  }
}
