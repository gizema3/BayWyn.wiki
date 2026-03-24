## Testing
Both manual and unit testings completed.

### Unit Testing
Problems identified within first unit testing has been solved.
1st Unit Testing
<img width="1886" height="496" alt="Screenshot 2026-03-24 181823" src="https://github.com/user-attachments/assets/cbf77adc-805e-46f0-90ae-b9112d34ee18" />
2nd Unit Testing
<img width="1842" height="410" alt="Screenshot 2026-03-24 181912" src="https://github.com/user-attachments/assets/86b47c84-3755-489f-afd3-ea19049e565c" />

### Manual Testing
No issues has been found.
<img width="754" height="512" alt="Screenshot 2026-03-24 185013" src="https://github.com/user-attachments/assets/86846267-7392-4888-884e-27c9b8258eb9" />
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-37e2dde2-7fff-363f-1797-0eec90400b75"><div dir="ltr" style="margin-left:0pt;" align="left">
Test No | Test Data | Expected Result | Actual Result | Comments
-- | -- | -- | -- | --
1 | OM login | Username: JonesPassword: j1234 | Pass |  
2 | A Login | Username: KapoorPassword: k1234 | Pass | None
3 | LC Login | Username: GavinPassword: g1234 | Pass | None
4 | C Login | Username:CourierPassword: c1234 | Pass | None
5 | Null login | Username and Password is blank and gives error message. | Pass | None
6 | Random login | Username: dsfdsPassword: Dsfds Gives Error Message | Pass | None
7 | OM Visibility | Only present role based features. | Pass | None
8 | A Visibility | Only present role based features. | Pass | None
9 | LC Visibility | Only present role based features. | Pass | None
10 | C Visibility | Only present role based features. | Pass | None
11 | Lunch Break | Blocks lunch break deliveries and presents error messages. | Pass | None
12 | Sunday Delivery | Blocks Sunday deliveries and presents error messages. | Pass | None
13 | Creating Delivery | Creates new delivery | Pass | None
14 | Update Delivery | Updates selected delivery | Pass | None
15 | Cancel Delivery | Cancels selected delivery | Pass | None
16 | Add contract | Creates new contract | Pass | None
17 | Update contract | Updates selected contract | Pass | None
18 | Today’s Courier Report | Displays today’s assignments | Pass | None
19 | Today’s Courier Report Empty | If there isn’t any deliveries, writes: “ Today’s assignments for courier:0” | Pass |  
20 | Current Month Jobs | Display current month’s jobs and presents the total number. | Pass | None
21 | Monthly Value Report | Calculates all fees. | Pass | None
22 | Accept Assignment | Accepts selected assignement | Pass | None
23 | Mark Delivered | Marks selected assignment as delivered | Pass | None
24 | Mark Delivered | An error message pops out if there is no selection. | Pass | None
25 | Accept Assignment | An error message pops out if there is no selection. | Pass | None

</div><br /></b><!--EndFragment-->
</body>
</html>
