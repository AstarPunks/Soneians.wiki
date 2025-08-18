# Build an EC2 instance on AWS

 * I am paying my respect to Rahul, the Soneians Guardian, by setting my region to Mumbai, India. ヽ(´ー`)ノ

<img width="209" height="45" alt="image" src="https://github.com/user-attachments/assets/07d4b81b-913a-400b-ba31-b87f785ce7bc" />

 * I always choose Debian as my Linux distribution.

<img width="1089" height="708" alt="image" src="https://github.com/user-attachments/assets/6a11b19e-ed2e-4d70-9496-88f6d68d57ea" />

 * As for the instance type, I choose **i3.2xlarge**, as recommended in the official documentation.

<img width="1001" height="152" alt="image" src="https://github.com/user-attachments/assets/5eadb946-909b-43fe-8acb-fbd6a7ba73f2" />

<img width="1084" height="212" alt="image" src="https://github.com/user-attachments/assets/b9329d42-9769-4265-a9dd-5df6592068bd" />

 * Create a key pair, proceed with the network settings, and leave the storage as default.

<img width="1091" height="183" alt="image" src="https://github.com/user-attachments/assets/ba53b7d8-4eae-4a4a-a8ef-7483fd6a717d" />

<img width="1084" height="630" alt="image" src="https://github.com/user-attachments/assets/0c6fb6dd-48b3-4358-b900-86ef65b5861a" />

<img width="1082" height="492" alt="image" src="https://github.com/user-attachments/assets/f9576a5a-f32d-49e5-9aeb-0ea68d3e4350" />

 * Let’s check the information of the EC2 instance that was finally created.

<img width="1403" height="684" alt="image" src="https://github.com/user-attachments/assets/47e6e4d7-8749-4577-920b-1b763b4a619a" />

 * If you can connect to the instance you built via SSH, the EC2 instance setup is complete!

```
$ ssh admin@13.127.120.9 -i keys/Soneians.pem
Linux ip-172-31-34-45 6.1.0-32-cloud-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.129-1 (2025-03-06) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
admin@ip-172-31-34-45:~$
```

# Installing Docker and Docker Compose

 * According to the official documentation, instructions for building a Minato node using binaries are expected to be released soon, but as of 2025/08/18 only the installation method using Docker and Docker Compose is provided, so we will follow that method.



# Build a Soneium Minato node

# References

 * https://docs.soneium.org/docs/builders/node

