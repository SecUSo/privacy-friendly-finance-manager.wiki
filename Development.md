# 1. General Important Classes

## MainActivity
This class is responsible for the main functionality of the app. It handles the following:

* Navigation (#onNavigationItemSelected)
* Create transactions
* Edit/delete transactions
* Display transactions
* Display total balance of transactions

## CategoryActivity
* Create categories
* Display categories
* Display category balances

# 2. Dialogs

## Dialog
* Create new transaction

## EditDialog
* Edit transaction

## DialogCategory
* Create new category

# 3. Database Classes
Finance Manager uses a sqlite database where tables for transactions and categories are stored. To organize these tables, the app uses the class PFASQLiteHelper.

## PFASQLiteHelper
This class extends SQLiteOpenHelper and is responsible for fundamental things such as:

* Create table for transactions
* Add data
* Update data
* Get all data
* Get balance
* Delete data
* Delete table

## CategorySQLiteHelper
This class extends SQLiteOpenHelper and is responsible for fundamental things such as:

* Create table for categories
* Add data
* Get all data
* Delete data
* Delete table
