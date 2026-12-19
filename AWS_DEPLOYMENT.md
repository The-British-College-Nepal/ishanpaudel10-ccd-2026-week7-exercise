# Week 7 AWS Elastic Beanstalk Deployment Evidence

Fill out every field below after deploying `calculator-webservice` (`target/calculator-webservice-1.0.0.jar`) to **AWS Elastic Beanstalk (Corretto 21 on Amazon Linux 2023)** and terminating the environment.

- **Student Name:** Ishan Paudel
- **Student ID:** c7576136
- **Planned AWS Region:** Sydney (`ap-southeast-2`)
- **Elastic Beanstalk URL:** http://ccd-week7-calculator-env.eba-yfzrhrx2.ap-southeast-2.elasticbeanstalk.com
- **Info Endpoint Tested (`/api/info`):** Yes returned {"service":"calculator-webservice","student":"Ishan Paudel"}.
- **Cleanup Confirmed (EB Environment Terminated):** Yes environment terminated and application deleted.

## Reflection & Observations
1. Spring Boot uses the `PORT` environment variable when it is set and defaults to port 5000. Elastic Beanstalk’s Java SE proxy forwards requests to port 5000 by default.
2. Against the live AWS URL, CalculatorClient returned HTTP 200 for all four operations with inputs 9 and 2: add 11.0, subtract 7.0, multiply 18.0, and divide 4.5.
3. SOAP wraps messages in an XML envelope, and WSDL can generate typed client stubs. The calculator’s REST endpoints return compact JSON and can be called directly with a browser, Postman, or Java’s built-in `HttpClient`.
4. Maven packaged the executable JAR and all five tests passed using Corretto 21. The deployment required an EC2 instance profile; an existing role was used with approval. The Mac lacked Java on PATH, so the official Corretto 21 archive was used for the live client.
5. Terminating the lab environment stops its EC2 instance from consuming further instance hours and removes the environment resources that Elastic Beanstalk created.

## Local verification

- The health, info, and addition requests from the supplied collection returned HTTP 200. The divide-by-zero request returned HTTP 400 with `{"error":"Cannot divide by zero"}`.
- For inputs 10 and 5, the Java client received HTTP 200 for all four operations and printed results of 15.0, 5.0, 50.0, and 2.0 for addition, subtraction, multiplication, and division respectively.
