Welcome to the spark-twitter-analysis wiki!


This project has been tested on spark1.2. Great tool for beginners who want to learn apache streaming and apache sql.

You need to build the project using sbt assembly plugin. If you are developing using eclipse sbt eclise will help you to read the source code very fast.


I have created one main class which needs to be run in backgroud using sbt-submit so that tweets for the keywords can be stored in parquet files. You need to provide one argument to this class where the keywords are located.

For Example

 /home/infoshore/java/spark-1.0.2/bin/spark-submit --class biz.infoshore.spark.Trends.CollectTwitterData  /home/infoshore/java/Trends/target/scala-2.10/Trends-assembly-1.0.jar keywords.txt
 yo interest are located.

 
Also there is another file AnalyzeTrends.scala. It have all the code you can run on spark shell to get the top hashtags, top urls as well top usermentioned in sorted form.

Dont hesitate to contact me on my email(pankajnarang81@gmail.com) If you have any difficulty