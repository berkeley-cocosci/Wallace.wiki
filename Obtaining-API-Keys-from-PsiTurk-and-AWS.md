# PsiTurk API Keys
Here is an example of how to obtain your PsiTurk API keys, with invalid API keys as the example. 

![Don't even try to use these API Keys, they've been reissued!](http://note.io/145nfz4)

# Amazon Web Services keys

One feature of the AWS API keys is that they are only displayed once, and while they can be regenerated that will render invalid previously generated keys. If you are running experiments using a laboratory account (or any other kind of group-owned account) if you regenerate keys that will stop other users who have previously generated keys from being able to use the AWS account. Unless you are sure that you will not be interrupting others' workflows, it is advised that you do **not** generate new API keys. 

A corollary is that when you create your AWS account be sure to record your values for the following keys:

    aws_access_key_id = 
    aws_secret_access_key = 

If you are not the primary user of the account, see if you can obtain these keys from others who have successfully been able to use AWS.