# Build an EC2 instance on AWS

 * I am paying my respect to Rahul, the Soneians Guardian, by setting my region to Mumbai, India. ヽ(´ー`)ノ

<img width="209" height="45" alt="image" src="https://github.com/user-attachments/assets/07d4b81b-913a-400b-ba31-b87f785ce7bc" />

 * I always choose Debian as my Linux distribution.

<img width="1089" height="708" alt="image" src="https://github.com/user-attachments/assets/6a11b19e-ed2e-4d70-9496-88f6d68d57ea" />

 * As for the instance type, I choose **i3.2xlarge**, as recommended in the official documentation.

<img width="1001" height="152" alt="image" src="https://github.com/user-attachments/assets/5eadb946-909b-43fe-8acb-fbd6a7ba73f2" />

<img width="1084" height="212" alt="image" src="https://github.com/user-attachments/assets/b9329d42-9769-4265-a9dd-5df6592068bd" />

 * Create a key pair and leave the network settings as default.

<img width="1091" height="183" alt="image" src="https://github.com/user-attachments/assets/ba53b7d8-4eae-4a4a-a8ef-7483fd6a717d" />

<img width="1084" height="630" alt="image" src="https://github.com/user-attachments/assets/0c6fb6dd-48b3-4358-b900-86ef65b5861a" />

 * I will prepare a 100GB disk size this time.

<img width="1088" height="495" alt="image" src="https://github.com/user-attachments/assets/e69f9643-514a-4e1b-8fc8-a1c18318842a" />

 * Let’s check the information of the EC2 instance that was finally created.

<img width="1395" height="673" alt="image" src="https://github.com/user-attachments/assets/a791dcf8-a5e1-4a32-8252-ecaa9bcc167a" />

 * If you can connect to the instance you built via SSH, the EC2 instance setup is complete!

```
$ ssh admin@15.206.146.171 -i keys/Soneians.pem

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
admin@ip-172-31-44-73:~$
```

# Installing Docker and Docker Compose

According to the official documentation, instructions for building a Minato node using binaries are expected to be released soon, but as of 2025/08/18 only the installation method using Docker and Docker Compose is provided, so we will follow that method.



# Build a Soneium Minato node

# References

 * https://docs.soneium.org/docs/builders/node

