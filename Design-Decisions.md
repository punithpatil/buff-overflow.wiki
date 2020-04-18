Our Web Application is based on Twitter Data Analysis for COVID-19. Below are our design decisions

* We have used **Tweepy API** and extracted tweets and dumped them in **MongoDB** instance hosted on **Amazon Web Services (EC2 Instance)**. We have used AWS based on its flexibility, ease of use and variety of features. 

* We have used **Python Flask** because of its flexibility and light-weight feature.

* For testing, we went with ****Python's unittest and magicmock**** libraries because of the simplicity and ease of use. Since our visualizations involved locations we have used **MapBox APIs** as it allowed us to create interactive maps and plots.

* For Continuous Integration, we went ahead with **Travis** after exploring many options because of its easy configuration, price, cloud-based setup and so on. 

* For Production Monitoring, we explored various options provided by AWS like **Cloud Watch**, Elastic Beanstalk, etc and decided on Cloud Watch because it provides set up for monitoring both application and infrastructure along with options to create alarms when parameter threshold has been reached so that action can be taken to resolve the issues.


**_Note: We will continuously update the document based on new design implementations or changes_**
