# Advanced Transaction

## Introduction

Advanced transaction is also a type of transaction,so it's consist of  one or more input and one or more output and need transaction fee.

Advanced transaction support a flexible combination of input and output, you can take multi-assert as input in one transaction , you can send the assert to many people and you can retire some assert. It can do many things depends on your business.

## Advanced transaction summary

Advanced transaction contain four type of actions

![](images/advanced_transaction_summary.png)

| Action     | Explain     |Input      |
| ---- | ---- | ---- |
| Issue     |issue some assert(the assert must be defined in your wallet)      | assert,amount     |
| Spend from account     | spend some assert from your account,regard as a input     | account,assert,amount     |
| Control with address     | specify the owner of the assert,regard as an output     |address,assert,amount      |
| Retire     |destroy the assert      |assert,amount      |

notice that four type of actions are Independent and relevant,we will introduce some usage below.

## Asset registration

if you want to register your assert to Bytom blockchain,advanced transaction will help you to achieve this goal.

### 1. Create an asset type

first of all, you must create a new assert type.

go to the asset page in Bytom wallet,press the "new" button.

![](images/advanced_transaction_new_assert.png)

fill in the alias,definition and key, submit the assert,and then you will find a new assert in your assert page.

but now it has no balance, you must issue the assert.

### 2. Issue asset

go to the transaction page and create a new transaction,choose advanced transaction.  

**add an "issue" action**(if you want to issue more,add more "issue" action)

like the picture below,I issue 1000 "MYASSERT"

![](images/advanced_transaction_issue_new.png)

**add a "Control with address" action**

fill in the control address(the owner of the assert),the assert and amount,the amount of the assert must equal to the amount when you issue the assert(if more than one address control the assert,the sum must equal to issue assert amount).

![](images/advanced_transaction_control_with_address.png)  

**add a "Spend by account" action**

this action is used for paying transaction fee,advanced transaction is known as a special transaction.the BTM fee is relevant to the volume of the input,more input more BTM.wallet version 1.0.2 don't support automatic calculation of transaction fee,so you may estimate the fee, the suggested price is 0.1 btm, if you fail you have to raise it .

![](images/advanced_transaction_spend_from_account.png)

now we complete the action and submit the transaction,wait for miner confirm.

after the transaction confirmed,you can see your assert in your balance page.

![](images/advanced_transaction_new_assert_balance.png)

## Batch transaction

you can send several asserts to several addresses in one transaction by using advanced transaction.for example, I will send 0.1 BTM and 500 MYASSERT to more than one addresses.

new transaction,choose advanced transaction.

**create two "Spend from account" actions**:

![](images/advanced_transaction_batch_transaction.png)

**create two "Control with address" actions**
notice that the sum of output action must equal to the input amount(the sum must 0.1BTM and 500 MYASSERT)

![](images/advanced_transaction_batch_address.png)

**Don't forget transaction fee**

create a "Control with address" action,fill in the BTM amount

submit the transaction and wait for confirming

## Destrory assert

if the assert has finished its misson(mainnet launch and destrory ERC20 token),Bytom wallet has support destrorying assert.

new transaction,choose advanced transaction

create a "Spend from account" action, fill in the assert you want to destrory

![](images/advanced_transaction_retire_assert.png)

create a "retire" action,choose what you want to destrory. the amount must equal to the input amount 

![](images/advanced_transaction_retire.png)

also don't forget to pay the fee

## Summary

we have introduced four actions of advanced transaction and three use scenarios, It is convenient and flexible.

but notice that it is just an ability, the asserts you regiestered are not certified by a professional institution,also have no legal effect, and no one will receive it if he can't trust you.so we must wait for professional application in Bytom blockchain.


