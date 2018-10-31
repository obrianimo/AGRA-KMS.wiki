### Background

There appears to be a bug in the application which has caused the site to go into a state such that whenever a document is uploaded it generates a LDP::Conflict error.  The error message looks like this:

![](https://user-images.githubusercontent.com/584916/45031782-d2aea080-b01d-11e8-90dc-a863b9d19112.png)

The error has been triggered by a couple of different issues (usually with their own error page) and the result is
that once the error occurs, documents can't be uploaded until the conflict is cleared.   Essentially, when a work is saved, the system will mint a new ID which is used to store the object into the repository. The system also manages the "state" of the identifiers it has used and when an error occurs the state of the identifiers gets out of sync with the repository.  In order to restore the system, the document which was being saved must be removed from the repository (the save didn't successfully complete the operation anyway).

### How to clean up the repository

There are two methods for cleaning up the repository.  Heres is the simplest.

1. Connect to the agra kms system using ssh, for example:

`ssh obrianimo@ec2-54-243-0-214.compute-1.amazonaws.com`

2. Go to the directory for the application:

`cd /cul/web/agra-kms.agra.org/rails-app/agra-kms/`

3.  Run rails console
`rails c`

4.  Enter the following at the prompt:
`[::Noid::Rails::Service.new.minter.mint, ::Noid::Rails::Service.new.minter.mint]`

There will be lots of output and at the end disylay an array with two "ids"

5.  Type "exit" at the prompt, then try uploading another documetn

Alternatively, the following will also clean up the repository.

First, you need to identify which resource is causing the conflict.  A modification of the code which creates a new resource has been modified such that if a LDP::Conflict occurs the error screen will display the URL of the resource in the repository causing the conflict.  For example:

Can't call create on an existing resource **http://localhost:8080/fedora/rest/dev/1g/05/fb/63/1g05fb638**

The bolded portion is the URL for the conflicting resource. Copy that URL.

Next, connect to the agra kms system using ssh, for example:

`ssh obrianimo@ec2-54-243-0-214.compute-1.amazonaws.com`

Once logged in, the curl command can be used to remove the conflicting resource as follows:

`curl -X DELETE http://localhost:8080/fedora/rest/dev/1g/05/fb/63/1g05fb638`

The repository uses something called a "tombstone" when storing resources so it has to be deleted as well.

`curl -X DELETE http://localhost:8080/fedora/rest/dev/1g/05/fb/63/1g05fb638/fcr:tombstone`

After executing these two commands, try to upload a document (preferably to a User or private collection).  The LDP::Conflict error may show again, but with a different URL.  Just execute the curl -X DELETE command on each resource until you're able to successfully upload a document.

# Permanently stopping the error

Unfortunately, while the general cause of the problem has been identified, the developers of the software in which the error occurs have not yet provided a permanent fix.  They are aware of the issue, however and hopefully we'll see a patch soon.

The kms.agra.org server has been updated to use sidekiq for job control which seems to have eliminated this error though there still may be some conditions which result in a LDP::Conflict error that we are not aware of.

