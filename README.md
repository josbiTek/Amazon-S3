Notes on Storage class
Standard class: This class is used when it involves frequently accessed data. It has higher storage cost but lower retrieval cost.
Standard-IA: For data that is accessed less often, but needs to be quickly available when needed, this storage class is required. It has lower storage cost than standard, but at higher retrieval cost.
Glacier: This is applicable when long-term archival of data is involved. It has very low storage cost but higher retrieval cost and slower access.


Steps you followed for versioning and replication.
-After the files have been uploaded into the s3 bucket, Bucket versioning was edited to enable the option.
-For cross region replication, the opetion was selection on the source s3bucket and target bucket in another region was picked, and everything was set to allow the existing objects to be replicated on the destination bucket.


The Shared Responsibility Model for Amazon S3 defines how security duties are divided between AWS and the customer. AWS is responsible for security of the cloud, which includes protecting the underlying infrastructure that runs S3—such as the hardware, software, networking, and physical facilities. AWS also ensures data durability and availability, maintaining redundancy across multiple Availability Zones to protect against data loss.
As the customer, you are responsible for security in the cloud. This means managing data access, permissions, and encryption. You control who can access your S3 buckets using IAM policies, bucket policies, and ACLs. You also decide how your data is encrypted—either using AWS-managed keys or your own. In short, AWS secures the platform itself, while you are responsible for securing and managing the data you store within it.
