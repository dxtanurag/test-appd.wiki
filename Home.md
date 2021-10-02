Main Class

com.appdynamics.appdtest
------------------------------------------------------------------------------------------------------
AppDTest.class

package com.appdynamics.appdtest;

public class AppDTest {
  public void process() {
    RandomUser.createRandomUser();
  }
  
  public void execute(int numOfReq, int interval) {
    try {
      for (int i = 1; i <= numOfReq; i++) {
        Thread.sleep(interval);
        process();
        if (i % 100 == 0)
          System.out.println("processed " + i + "/" + numOfReq); 
      } 
      System.out.println("processed all " + numOfReq + ".");
    } catch (InterruptedException e) {
      e.printStackTrace();
    } 
  }
}

--------------------------------------

AppDTestMain.class

package com.appdynamics.appdtest;

public class AppDTestMain {
  public static void main(String[] args) {
    int reqPerMin = Integer.parseInt(System.getProperty("reqPerMin", "200"));
    int runMinutes = Integer.parseInt(System.getProperty("runMinutes", "10"));
    int numOfReq = reqPerMin * runMinutes;
    int interval = Math.abs(60000 / reqPerMin);
    System.out.println("Requests per Minute : " + reqPerMin);
    System.out.println("Run for : " + runMinutes + " minutes");
    System.out.println("Total number of requests : " + numOfReq);
    System.out.println("Requests are generated every : " + interval + " milliseconds");
    AppDTest client = new AppDTest();
    client.execute(numOfReq, interval);
  }
}
--------------------------------------------------------------
RandomUser.class

package com.appdynamics.appdtest;

import java.util.Random;

public class RandomUser {
  private static String[] unames = new String[] { 
      "Maria", "Fernando", "Jorge", "Jose", "Magaly", "Inigo", "Marta", "Raquel", "Adrian", "Alba", 
      "Martin", "Luna", "Victoria", "Diego" };
  
  private static String[] surnames = new String[] { 
      "Gomez", "Gonzalez", "Sanchez", "Maldonado", "Borrego", "Gabriel", "Garcia", "Soto", "Baena", "Fernandez", 
      "Navarro", "Ribas", "Crespi", "Lopez", "Aguilar", "de la Torre", "de la Hoz", "Bermejo", "Madrid", "Exposito", 
      "Aguilera", "Abad", "Aguado", "Alamo", "Amor", "Beltran", "Bronet", "Bellido", "Galvan", "Herrero", 
      "Sotelo" };
  
  private static String[] genders = new String[] { "male", "male", "male", "male", "male", "female", "female", "female", "female" };
  
  public static User createRandomUser() {
    Random rn = new Random(System.currentTimeMillis());
    int unIndx = rn.nextInt(unames.length);
    int snIndx = rn.nextInt(surnames.length);
    int gIndx = rn.nextInt(genders.length);
    User user = new User();
    user.setName(unames[unIndx]);
    user.setSurName(surnames[snIndx]);
    user.setGender(genders[gIndx]);
    return user;
  }
}

------------------------------------------------------------------------------------------------------------------------------------

User.class

package com.appdynamics.appdtest;

import java.io.Serializable;

public class User implements Serializable {
  private static final long serialVersionUID = 999999999L;
  
  private String name;
  
  private String surName;
  
  private String gender;
  
  public String getName() {
    return this.name;
  }
  
  public void setName(String name) {
    this.name = name;
  }
  
  public String getSurName() {
    return this.surName;
  }
  
  public void setSurName(String surName) {
    this.surName = surName;
  }
  
  public String getGender() {
    return this.gender;
  }
  
  public void setGender(String gender) {
    this.gender = gender;
  }
  
  public String toString() {
    StringBuffer userDetails = new StringBuffer();
    userDetails.append("name : ").append(this.name).append(", surname : ").append(this.surName).append(", gender : ").append(this.gender);
    return userDetails.toString();
  }
}

-----------------------------------


META-INF.MANIFEST.MF

Manifest-Version: 1.0
Class-Path: .
Main-Class: com.appdynamics.appdtest.AppDTestMain

----------------------------------------------------

Start Aplication/Agent


#!/bin/bash

APP_AGENT_PATH=<AppD Agent Home>/javaagent.jar

REQ_PER_MIN=200
RUN_FOR_MIN=10

echo "java  -javaagent:$APP_AGENT_PATH -Dappdynamics.agent.applicationName=<Application Name> -Dappdynamics.agent.tierName=TestAppTier -Dappdynamics.agent.nodeName=TestNode1 -DreqPerMin=$REQ_PER_MIN -DrunMinutes=$RUN_FOR_MIN -jar <testagent path>/appdtest.jar"
echo "AppD Test Application started. Should appear on the controller in a couple of minutes."
echo "Incase of any issues, refer to logs directory of java App Server agent."

echo "AppD Test Application execution completed."
