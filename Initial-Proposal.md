# The Professional's Library
## Overview
* A veterinary pathologist I know has a sizeable library of expensive reference textbooks. She wished there was an application that would allow professionals like her to catalog their collection for tax, insurance and purchase planning purposes. Additional features I thought up later include a lend/borrow system and more in-depth categorization.
* She often attends conferences where textbook sellers are willing to cut deals on these spendy texts (like $300 for a $800 set). The problem is she can't remember all the books and which editions she already owns. A primary use case of the application would be to allow the user to list her collection from a phone or website.
## Features
* ### Cataloging Simplicity
    * User need only enter the textbook's ISBN to have much of the info filled in automatically. For books with barcodes, just snap a photo of the code.
* ### Easy Itemization
    * User can enter the date and price of a purchase which can be printed out later to aid the professional in listing tax deductions.
    * The list could also be useful for insurance purposes, such as if the professional wanted to insure their property for reimbursement after a disaster.
* ### Mobile/Remote Access
    * (This may be a built-in feature if the program is done as a mobile device app or web app; I felt it important to list because the feature is extremely necessary to satisfy a key user story.)
* ### Track Book Loans
    * Add info about who you have loaned a book to, when it was loaned and when you expect it back.
    * Check a box on the acquire/purchase page to mark the book as loaned to you instead of bought.
    * Access a list of books on-loan or loaned-out for easy reference.
* ### Sub-Collection Organization Options
    * Books can be listed by room or shelf to make shelving and locating easier.
    * Users can create custom tags for books, such as [gift] or [virology].
## Technologies
* ### Android
    * Mobile devices enable the ready use of cameras for barcode scanning and address the mobile access requirement.
    * Other platforms are possible, such as making this as a web app, but being phone-tested and phone-friendly is crucial.
* ### SQL or SQLite
    * A database is likely to be the best way to manage the textbook info. Android has built-in SQL and SQLite data storage capabilities that should suit the needs of this application.
* ### Python ISBNTools module?
    * Found through cursory research, this may or may not be the easiest way to handle ISBNs.
## What you'll have to learn
* ### ISBN APIs
    * Amazon  and Google Books both maintain APIs for pulling book information by ISBN. (It's also possible that professional books, like "Parasitology of North American Reptiles," are only covered by more specialized organizations that don't have nifty APIs.)
* ### Barcode APIs
    * I've never worked with them, but I'm sure there are dozens of them.
* ### Tax Deduction Requirements
    * Particularly, is listing what the purchase is for, the date and the price enough?
* ### Insurance Requirements
    * What information do insurance companies want in order to accept a claim?
