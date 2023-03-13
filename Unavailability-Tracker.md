## February 2023 
This project was initially hosted in Heroku. On 02/07/2023, I noticed that my Heroku account was gone. Therefore, the backend of my website alongside multiple other projects that were hosted there was also gone. The front end went down because it could not handle errors from API calls gracefully.
- Solution: 
  - The backend is deployed to Elastic Beanstalk. SSL Certification is configured using AWS Certificate Manager. 
  - Error handler is added to the front end. 

Lesson learned; Heroku automatically deleted your account if you hadn't logged in for 365 days. 

## March 2023
I noticed that my AWS Bill was high. This is because Elastic Beanstalk by default configures a load balancer for the app. A load balancer is billed by the hour, not by usage. To solve this, I opt for Elastic Beanstalk Single-Instance instead. This removes the need for a load balancer, so I could minimize the cost of maintaining my application. 
It turns out that AWS Certificate Manager requires a load balancer (or a Cloudfront distribution). It's not possible to use the certificate directly with an instance. 
- Solution: https://www.youtube.com/watch?v=zTXS3a67-9c (but I generated the SSL certificate with certbot instead).