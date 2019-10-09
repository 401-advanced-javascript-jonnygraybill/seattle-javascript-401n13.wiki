## Introduction to Redux

### Getting to Know Redux

* Redux is a predictable state container for JavaScript apps.

* Redux takes away some of the hassles faced with state management in large applications. It provides you with a great developer experience, and makes sure that the testability of your app isn’t sacrificed for any of those.

### Example

* You wake up one morning, and head to the bank as quickly as possible. While going to the bank there’s just one intention / action you’ve got in mind: to WITHDRAW_MONEY.

* The bank has money in the vault, but you have to talk to the Cashier to help you follow a due process for withdrawing your own money.

* The Cashier, from their computer, then enters some commands and delivers your cash to you.

* The Bank Vault is to the bank what the Redux Store is to Redux.

* Within your application, you don’t spend money. Instead, the state of your application is like the money you spend. The entire user interface of your application is a function of your state.

* Just like the bank vault keeps your money safe in the bank, the state of your application is kept safe by something called a store. So, the store keeps your “money” or state intact.