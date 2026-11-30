📦 Simple CRUD System

This is a simple CRUD (Create, Read, Update, Delete) system built with Laravel (PHP) & MySQL and styled using Bootstrap.
The system also supports data export to Excel for easy reporting and management.

🚀 Features

✅ Create new records

✅ View and list records in a Bootstrap-styled table

✅ Update existing records

✅ Delete records

✅ Export all records to Excel file

🛠️ Technologies Used

PHP / Laravel 10 (core logic)

MySQL (Database)

Bootstrap 5 (Frontend UI)

maatwebsite/excel (Excel export)

⚡ Installation

Clone this repository and unzip the project (the source is packaged as contactform.zip):

git clone https://github.com/Solimansorks/CRUD-Simple-System.git
cd CRUD-Simple-System
unzip contactform.zip
cd contactform

Install and run:

composer install
cp .env.example .env
php artisan key:generate
(set your MySQL credentials in .env)
php artisan migrate
php artisan serve
