# How to host a static website using AWS S3, Route 53

# Create a bucket

Buckets are containers for data stored in S3.

Basically, this is your storage portion that you can work on the website in s3. The bucket is a unique object. (i.e: No two buckets have the same name in S3 until one is deleted.)

Select region: N. Virginia

Bucket name: nextwork-website-project-nipuni

Object Ownership: ACLs enabled (ACLs are the way to go if you want to manage access for each object in your bucket individually.)

Tick off ?Block all public access in Block Public Access settings for this bucket and put a tick to the ?I acknowledge that the current settings might result in this bucket and the objects within becoming public.?

Enable Bucket Versioning

Keep the other settings as it are and hit ?create bucket.?

# Upload files/folders to the bucket.

![](/images/yvZ_Image_1.png)

Allow ACL permission to all folders and files using

Select all -> Actions -> Make public using ACL

# Create a static website

properties-> scroll down to the end -> Static web hosting-> edit -> Static website hosting -> type home HTML file in index document -> click save changes

Now we can see a link to the website

?[http://nipunisenani.click.s3-website-us-east-1.amazonaws.com ](http://nipunisenani.click.s3-website-us-east-1.amazonaws.com/)?

# Special Actions

## Securely sharing an object using a preasigned URL

When we need to share an individual object for a **limited** amount of time \
1. Upload the document that needs to be shared with time sensitivity. \
2. Select->Actions->Shared with presigned URL

3. Give the amount of time that it needs to be activated. \
4. The link to this URL is already copied to the clipboard. \
5. Share it and once the time out, document access will be revoked

![](/images/M4k_Image_2.png)

## Using a bucket policy to secure your bucket

When lot of people have access to the bucket and you want no one to delete the HTML file, you can apply bucket policy

Permission-> Bucket policy -> edit

{

?Version?: ?2012-10-17?,

?Id? : ?MyBucketPolicy?,

?Statement? : [ {

?Sid? : ?BucketPutDelete?,

?Effect?: ?Deny?,

?Principal? :?*?, \
?Action?:?s3:DeleteObject?,

Resource?:?arn:aws:s3:::<bucket-name>/<object-name>?

} ]

}

Here

<bucket-name>: name given to the bucket

<object-name>: file that needs to be protected

![](/images/qqz_Image_3.png)

![](/images/HNv_Image_4.png)

## Updating your website

Edit the .html file \
Eg, rename `<First Name> to Nipuni in Everyone <First Name> should be in a <span class="text-span"> save the file.`

Click the index.html file in the bucket -> upload -> upload the edited index.html file. \
This action replaces the current HTML file with the new one, since Bucket knows there cannot be two HTML files with the same name.

Make sure to give ACL access again to the newly uploaded HTML file; otherwise, you will get a 403 error when opening the age.

## Bucket versioning

When we want to keep the old versions of the object, we need this option. \
E.g., if we upload a new version of a file, the old file is replaced with the new one. The original file is lost. If you delete a file, it is permanently deleted; you can?t get it back.

When bucket versioning is turned on, changed and deleted versions of files are saved.

We create this access when the bucket is created. \
To access the old versions of the files, click on the show versions.

![](/images/Cz8_Image_5.png)

To recover the old version, click on the file link. Under the object actions - we can manage how we want to manage this file.

![](/images/Tnp_Image_6.png)

## Host your website on your own special domain. (An Important one)

### Create your own domai using Route 53

Route 53 is a service that allows you to purchase domain names.

1. Type in AWS search bar Route 53

2. Click the Domain registration in the dashboard

3. Enter a domain name

Eg: nipunisenani.click

Pricing starts at around 3.00 USD per year, and top-level domains (TLD,.com,.io, etc.) are more expensive. ?<nam>.click? is the lowest.

Select your preference and checkout.

### Hosting the website inside the domain.

One requirement here is that bucket name = domain name. \
 \
For demo purposes, to publish the existent bucket content inside the domain , we created another bucket and named it with the domain name ?nipunisenani.click? (including the .click part)

To publish the bucket, \
Route 53->hosted zones -> click the domain-> click ?create record.?

![](/images/tzO_Image_7.png)

![](/images/NTK_Image_8.png)

![](/images/fFs_Image_9.png)

Now when you type ?nipunisenani.click?  you will see the web page in your own domain.

![](/images/mOZ_Image_10.png)

## Delete resources (otherwise will get charged)

![](/images/Rks_Image_11.png)

![](/images/bZU_Image_12.png)

Empty the bucket before deleting the bucket. \
Once you emptied the bucket, go back to the General Purpose Buckets section, click again on the bucket, and delete, and it will be permanently removed.
