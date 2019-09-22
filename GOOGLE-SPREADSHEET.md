Welcome to the NOVA456 wiki!

 EDIT HERE

# SPREADSHEET FORMAT
DATE
12/9/19 ---10-12 ---occupied 
           12-1     available
           1-3      available
           3-4      occupied


# CODE FOR CURRENT DATE
import java.time.LocalDate; // import the LocalDate class
public class MyClass {
  public static void main(String[] args) {
    LocalDate myObj = LocalDate.now(); // Create a date object
    System.out.println(myObj); // Display the current date
  }
}

#CODE FOR FUTURE DATE
Calendar cal = Calendar.getInstance();
System.out.println("current date: " + cal.getTime());
cal.add(Calendar.DATE, 7);
System.out.println("7 days later: " + cal.getTime());


#CREATING GOOGLE SPREADSHEET AS YOUR WEBSITE DATABASE
https://medium.com/@jaejohns/how-to-use-google-sheets-as-your-website-database-b0f2f13d0396 //*ARTICLE*//
https://blog.usejournal.com/how-to-use-google-sheets-as-a-cms-or-a-database-f9d8e736fdce     //*ARTICLE*//



#JAVASCRIPT CODE FOR WEBSITE WITH GOOGLE SPREADSHEET
function init() {
Tabletop.init( { key: ‘https://docs.google.com/spreadsheets/d/0AmYzu_s7QHsmdDNZUzRlYldnWTZCLXdrMXlYQzVxSFE/pubhtml',
//URL OF OUR SPREADSHEET
callback: function(data, tabletop) {
console.log(data)
},
simpleSheet: true } )
}
window.addEventListener(‘DOMContentLoaded’, init)


#html code for login page

<!DOCTYPE html>
<html>
<head>
	<title>PHP and MySQL - Login with Google Account Example</title>
	<link href="//netdna.bootstrapcdn.com/bootstrap/3.0.0/css/bootstrap.min.css" rel="stylesheet" id="bootstrap-css">
	<link href="mycss.css" rel="stylesheet">
	<script src="//netdna.bootstrapcdn.com/bootstrap/3.0.0/js/bootstrap.min.js"></script>
	<script src="//code.jquery.com/jquery-1.11.1.min.js"></script>
