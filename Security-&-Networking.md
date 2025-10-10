<img width="890" height="692" alt="2025-01-03_22-31-02_9186" src="https://github.com/user-attachments/assets/dba15b30-9c20-4447-ae3f-dfb75f8da222" />

# Security Concerns

FooocusPlus started with the SimpleSDXL2 fork of Fooocus. I was happy with Simple until my colleague, Mr. Redmond, discovered [a lot of insecure code](https://github.com/LykosAI/StabilityMatrix/security/advisories/GHSA-qq8j-phpf-c63j). On top of that, the Simple developer released a new version that required you to give out your mobile number to a source in China before you could use features such as Flux.

For example, SimpleSDXL2 collected the following information:
* _Local IP Address_
* _Public IP address_
* _MAC address (unique to each network/WiFi card)_
* _Hard drive partition UUID_
* _GPU memory_

## The First Goal of FooocusPlus

So one of the primary goals of FooocusPlus was not only to close all those security holes, but raise the security level by closing some possible threats that were present in the original Fooocus.

In my career, network abilities were standard in most of our systems. However, we had very strong protection from outside and inside threats, the type of protection levels that are typically not available to or affordable by a typical Fooocus user.

Nonetheless, there are many threats from outside our local computers, whether you are protected from them or not. Due to the randomness of hacker threats, the argument that "Nobody would bother with me, I'm a nobody", is not a valid one.

## An Effort to Increase Personal Security

While FooocusPlus is not really a high security program, at least we have made an effort to somewhat reduce the threat level.

So with my apologies, I must say that FooocusPlus is not and never will be a networking product.

<img width="890" height="498" alt="2024-12-18_10-36-19_3322" src="https://github.com/user-attachments/assets/34218b36-224b-4291-ace5-cfa5535a26e2" />