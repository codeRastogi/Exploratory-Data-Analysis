[Exploratory Data Analysis.md](https://github.com/user-attachments/files/25608969/Exploratory.Data.Analysis.md)
# Exploratory Data Analysis

Understanding the dataset to explore how the data is present in the database and if there is a need of creating some aggregated tables that can help with:
* Vendor selection for profitability
* Product Pricing Optimization


```python
import pandas as pd
import sqlite3
```


```python
# creating database connection
conn = sqlite3.connect('inventory.db')
```


```python
#checking table 
tables = pd.read_sql_query("SELECT name from sqlite_master WHERE type = 'table'",conn)
tables
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>vendor_invoice</td>
    </tr>
    <tr>
      <th>1</th>
      <td>begin_inventory</td>
    </tr>
    <tr>
      <th>2</th>
      <td>end_inventory</td>
    </tr>
    <tr>
      <th>3</th>
      <td>purchases</td>
    </tr>
    <tr>
      <th>4</th>
      <td>purchase_prices</td>
    </tr>
    <tr>
      <th>5</th>
      <td>sales</td>
    </tr>
  </tbody>
</table>
</div>




```python
for table in tables['name']:
    queryforCount = f"SELECT COUNT(*) as count FROM {table}"
    queryForDisplayDF = f"SELECT * from {table} limit 5"
    print('-'*10, f'{table}','-'*10)
    print('count of records: ', pd.read_sql_query(queryforCount, conn)['count'].values[0])
    display(pd.read_sql_query(queryForDisplayDF, conn))
```

    ---------- vendor_invoice ----------
    count of records:  5543
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>VendorNumber</th>
      <th>VendorName</th>
      <th>InvoiceDate</th>
      <th>PONumber</th>
      <th>PODate</th>
      <th>PayDate</th>
      <th>Quantity</th>
      <th>Dollars</th>
      <th>Freight</th>
      <th>Approval</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>105</td>
      <td>ALTAMAR BRANDS LLC</td>
      <td>2024-01-04</td>
      <td>8124</td>
      <td>2023-12-21</td>
      <td>2024-02-16</td>
      <td>6</td>
      <td>214.26</td>
      <td>3.47</td>
      <td>None</td>
    </tr>
    <tr>
      <th>1</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-01-07</td>
      <td>8137</td>
      <td>2023-12-22</td>
      <td>2024-02-21</td>
      <td>15</td>
      <td>140.55</td>
      <td>8.57</td>
      <td>None</td>
    </tr>
    <tr>
      <th>2</th>
      <td>388</td>
      <td>ATLANTIC IMPORTING COMPANY</td>
      <td>2024-01-09</td>
      <td>8169</td>
      <td>2023-12-24</td>
      <td>2024-02-16</td>
      <td>5</td>
      <td>106.60</td>
      <td>4.61</td>
      <td>None</td>
    </tr>
    <tr>
      <th>3</th>
      <td>480</td>
      <td>BACARDI USA INC</td>
      <td>2024-01-12</td>
      <td>8106</td>
      <td>2023-12-20</td>
      <td>2024-02-05</td>
      <td>10100</td>
      <td>137483.78</td>
      <td>2935.20</td>
      <td>None</td>
    </tr>
    <tr>
      <th>4</th>
      <td>516</td>
      <td>BANFI PRODUCTS CORP</td>
      <td>2024-01-07</td>
      <td>8170</td>
      <td>2023-12-24</td>
      <td>2024-02-12</td>
      <td>1935</td>
      <td>15527.25</td>
      <td>429.20</td>
      <td>None</td>
    </tr>
  </tbody>
</table>
</div>


    ---------- begin_inventory ----------
    count of records:  206529
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>InventoryId</th>
      <th>Store</th>
      <th>City</th>
      <th>Brand</th>
      <th>Description</th>
      <th>Size</th>
      <th>onHand</th>
      <th>Price</th>
      <th>startDate</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1_HARDERSFIELD_58</td>
      <td>1</td>
      <td>HARDERSFIELD</td>
      <td>58</td>
      <td>Gekkeikan Black &amp; Gold Sake</td>
      <td>750mL</td>
      <td>8</td>
      <td>12.99</td>
      <td>2024-01-01</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1_HARDERSFIELD_60</td>
      <td>1</td>
      <td>HARDERSFIELD</td>
      <td>60</td>
      <td>Canadian Club 1858 VAP</td>
      <td>750mL</td>
      <td>7</td>
      <td>10.99</td>
      <td>2024-01-01</td>
    </tr>
    <tr>
      <th>2</th>
      <td>1_HARDERSFIELD_62</td>
      <td>1</td>
      <td>HARDERSFIELD</td>
      <td>62</td>
      <td>Herradura Silver Tequila</td>
      <td>750mL</td>
      <td>6</td>
      <td>36.99</td>
      <td>2024-01-01</td>
    </tr>
    <tr>
      <th>3</th>
      <td>1_HARDERSFIELD_63</td>
      <td>1</td>
      <td>HARDERSFIELD</td>
      <td>63</td>
      <td>Herradura Reposado Tequila</td>
      <td>750mL</td>
      <td>3</td>
      <td>38.99</td>
      <td>2024-01-01</td>
    </tr>
    <tr>
      <th>4</th>
      <td>1_HARDERSFIELD_72</td>
      <td>1</td>
      <td>HARDERSFIELD</td>
      <td>72</td>
      <td>No. 3 London Dry Gin</td>
      <td>750mL</td>
      <td>6</td>
      <td>34.99</td>
      <td>2024-01-01</td>
    </tr>
  </tbody>
</table>
</div>


    ---------- end_inventory ----------
    count of records:  224489
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>InventoryId</th>
      <th>Store</th>
      <th>City</th>
      <th>Brand</th>
      <th>Description</th>
      <th>Size</th>
      <th>onHand</th>
      <th>Price</th>
      <th>endDate</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1_HARDERSFIELD_58</td>
      <td>1</td>
      <td>HARDERSFIELD</td>
      <td>58</td>
      <td>Gekkeikan Black &amp; Gold Sake</td>
      <td>750mL</td>
      <td>11</td>
      <td>12.99</td>
      <td>2024-12-31</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1_HARDERSFIELD_62</td>
      <td>1</td>
      <td>HARDERSFIELD</td>
      <td>62</td>
      <td>Herradura Silver Tequila</td>
      <td>750mL</td>
      <td>7</td>
      <td>36.99</td>
      <td>2024-12-31</td>
    </tr>
    <tr>
      <th>2</th>
      <td>1_HARDERSFIELD_63</td>
      <td>1</td>
      <td>HARDERSFIELD</td>
      <td>63</td>
      <td>Herradura Reposado Tequila</td>
      <td>750mL</td>
      <td>7</td>
      <td>38.99</td>
      <td>2024-12-31</td>
    </tr>
    <tr>
      <th>3</th>
      <td>1_HARDERSFIELD_72</td>
      <td>1</td>
      <td>HARDERSFIELD</td>
      <td>72</td>
      <td>No. 3 London Dry Gin</td>
      <td>750mL</td>
      <td>4</td>
      <td>34.99</td>
      <td>2024-12-31</td>
    </tr>
    <tr>
      <th>4</th>
      <td>1_HARDERSFIELD_75</td>
      <td>1</td>
      <td>HARDERSFIELD</td>
      <td>75</td>
      <td>Three Olives Tomato Vodka</td>
      <td>750mL</td>
      <td>7</td>
      <td>14.99</td>
      <td>2024-12-31</td>
    </tr>
  </tbody>
</table>
</div>


    ---------- purchases ----------
    count of records:  2372474
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>InventoryId</th>
      <th>Store</th>
      <th>Brand</th>
      <th>Description</th>
      <th>Size</th>
      <th>VendorNumber</th>
      <th>VendorName</th>
      <th>PONumber</th>
      <th>PODate</th>
      <th>ReceivingDate</th>
      <th>InvoiceDate</th>
      <th>PayDate</th>
      <th>PurchasePrice</th>
      <th>Quantity</th>
      <th>Dollars</th>
      <th>Classification</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>69_MOUNTMEND_8412</td>
      <td>69</td>
      <td>8412</td>
      <td>Tequila Ocho Plata Fresno</td>
      <td>750mL</td>
      <td>105</td>
      <td>ALTAMAR BRANDS LLC</td>
      <td>8124</td>
      <td>2023-12-21</td>
      <td>2024-01-02</td>
      <td>2024-01-04</td>
      <td>2024-02-16</td>
      <td>35.71</td>
      <td>6</td>
      <td>214.26</td>
      <td>1</td>
    </tr>
    <tr>
      <th>1</th>
      <td>30_CULCHETH_5255</td>
      <td>30</td>
      <td>5255</td>
      <td>TGI Fridays Ultimte Mudslide</td>
      <td>1.75L</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>8137</td>
      <td>2023-12-22</td>
      <td>2024-01-01</td>
      <td>2024-01-07</td>
      <td>2024-02-21</td>
      <td>9.35</td>
      <td>4</td>
      <td>37.40</td>
      <td>1</td>
    </tr>
    <tr>
      <th>2</th>
      <td>34_PITMERDEN_5215</td>
      <td>34</td>
      <td>5215</td>
      <td>TGI Fridays Long Island Iced</td>
      <td>1.75L</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>8137</td>
      <td>2023-12-22</td>
      <td>2024-01-02</td>
      <td>2024-01-07</td>
      <td>2024-02-21</td>
      <td>9.41</td>
      <td>5</td>
      <td>47.05</td>
      <td>1</td>
    </tr>
    <tr>
      <th>3</th>
      <td>1_HARDERSFIELD_5255</td>
      <td>1</td>
      <td>5255</td>
      <td>TGI Fridays Ultimte Mudslide</td>
      <td>1.75L</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>8137</td>
      <td>2023-12-22</td>
      <td>2024-01-01</td>
      <td>2024-01-07</td>
      <td>2024-02-21</td>
      <td>9.35</td>
      <td>6</td>
      <td>56.10</td>
      <td>1</td>
    </tr>
    <tr>
      <th>4</th>
      <td>76_DONCASTER_2034</td>
      <td>76</td>
      <td>2034</td>
      <td>Glendalough Double Barrel</td>
      <td>750mL</td>
      <td>388</td>
      <td>ATLANTIC IMPORTING COMPANY</td>
      <td>8169</td>
      <td>2023-12-24</td>
      <td>2024-01-02</td>
      <td>2024-01-09</td>
      <td>2024-02-16</td>
      <td>21.32</td>
      <td>5</td>
      <td>106.60</td>
      <td>1</td>
    </tr>
  </tbody>
</table>
</div>


    ---------- purchase_prices ----------
    count of records:  12261
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Brand</th>
      <th>Description</th>
      <th>Price</th>
      <th>Size</th>
      <th>Volume</th>
      <th>Classification</th>
      <th>PurchasePrice</th>
      <th>VendorNumber</th>
      <th>VendorName</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>58</td>
      <td>Gekkeikan Black &amp; Gold Sake</td>
      <td>12.99</td>
      <td>750mL</td>
      <td>750</td>
      <td>1</td>
      <td>9.28</td>
      <td>8320</td>
      <td>SHAW ROSS INT L IMP LTD</td>
    </tr>
    <tr>
      <th>1</th>
      <td>62</td>
      <td>Herradura Silver Tequila</td>
      <td>36.99</td>
      <td>750mL</td>
      <td>750</td>
      <td>1</td>
      <td>28.67</td>
      <td>1128</td>
      <td>BROWN-FORMAN CORP</td>
    </tr>
    <tr>
      <th>2</th>
      <td>63</td>
      <td>Herradura Reposado Tequila</td>
      <td>38.99</td>
      <td>750mL</td>
      <td>750</td>
      <td>1</td>
      <td>30.46</td>
      <td>1128</td>
      <td>BROWN-FORMAN CORP</td>
    </tr>
    <tr>
      <th>3</th>
      <td>72</td>
      <td>No. 3 London Dry Gin</td>
      <td>34.99</td>
      <td>750mL</td>
      <td>750</td>
      <td>1</td>
      <td>26.11</td>
      <td>9165</td>
      <td>ULTRA BEVERAGE COMPANY LLP</td>
    </tr>
    <tr>
      <th>4</th>
      <td>75</td>
      <td>Three Olives Tomato Vodka</td>
      <td>14.99</td>
      <td>750mL</td>
      <td>750</td>
      <td>1</td>
      <td>10.94</td>
      <td>7245</td>
      <td>PROXIMO SPIRITS INC.</td>
    </tr>
  </tbody>
</table>
</div>


    ---------- sales ----------
    count of records:  25650726
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>InventoryId</th>
      <th>Store</th>
      <th>Brand</th>
      <th>Description</th>
      <th>Size</th>
      <th>SalesQuantity</th>
      <th>SalesDollars</th>
      <th>SalesPrice</th>
      <th>SalesDate</th>
      <th>Volume</th>
      <th>Classification</th>
      <th>ExciseTax</th>
      <th>VendorNo</th>
      <th>VendorName</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1_HARDERSFIELD_1004</td>
      <td>1</td>
      <td>1004</td>
      <td>Jim Beam w/2 Rocks Glasses</td>
      <td>750mL</td>
      <td>1</td>
      <td>16.49</td>
      <td>16.49</td>
      <td>2024-01-01</td>
      <td>750.0</td>
      <td>1</td>
      <td>0.79</td>
      <td>12546</td>
      <td>JIM BEAM BRANDS COMPANY</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1_HARDERSFIELD_1004</td>
      <td>1</td>
      <td>1004</td>
      <td>Jim Beam w/2 Rocks Glasses</td>
      <td>750mL</td>
      <td>2</td>
      <td>32.98</td>
      <td>16.49</td>
      <td>2024-01-02</td>
      <td>750.0</td>
      <td>1</td>
      <td>1.57</td>
      <td>12546</td>
      <td>JIM BEAM BRANDS COMPANY</td>
    </tr>
    <tr>
      <th>2</th>
      <td>1_HARDERSFIELD_1004</td>
      <td>1</td>
      <td>1004</td>
      <td>Jim Beam w/2 Rocks Glasses</td>
      <td>750mL</td>
      <td>1</td>
      <td>16.49</td>
      <td>16.49</td>
      <td>2024-01-03</td>
      <td>750.0</td>
      <td>1</td>
      <td>0.79</td>
      <td>12546</td>
      <td>JIM BEAM BRANDS COMPANY</td>
    </tr>
    <tr>
      <th>3</th>
      <td>1_HARDERSFIELD_1004</td>
      <td>1</td>
      <td>1004</td>
      <td>Jim Beam w/2 Rocks Glasses</td>
      <td>750mL</td>
      <td>1</td>
      <td>14.49</td>
      <td>14.49</td>
      <td>2024-01-08</td>
      <td>750.0</td>
      <td>1</td>
      <td>0.79</td>
      <td>12546</td>
      <td>JIM BEAM BRANDS COMPANY</td>
    </tr>
    <tr>
      <th>4</th>
      <td>1_HARDERSFIELD_1005</td>
      <td>1</td>
      <td>1005</td>
      <td>Maker's Mark Combo Pack</td>
      <td>375mL 2 Pk</td>
      <td>2</td>
      <td>69.98</td>
      <td>34.99</td>
      <td>2024-01-09</td>
      <td>375.0</td>
      <td>1</td>
      <td>0.79</td>
      <td>12546</td>
      <td>JIM BEAM BRANDS COMPANY</td>
    </tr>
  </tbody>
</table>
</div>



```python
purchases = pd.read_sql_query("select * from purchases where VendorNumber = 4466", conn)
purchases
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>InventoryId</th>
      <th>Store</th>
      <th>Brand</th>
      <th>Description</th>
      <th>Size</th>
      <th>VendorNumber</th>
      <th>VendorName</th>
      <th>PONumber</th>
      <th>PODate</th>
      <th>ReceivingDate</th>
      <th>InvoiceDate</th>
      <th>PayDate</th>
      <th>PurchasePrice</th>
      <th>Quantity</th>
      <th>Dollars</th>
      <th>Classification</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>30_CULCHETH_5255</td>
      <td>30</td>
      <td>5255</td>
      <td>TGI Fridays Ultimte Mudslide</td>
      <td>1.75L</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>8137</td>
      <td>2023-12-22</td>
      <td>2024-01-01</td>
      <td>2024-01-07</td>
      <td>2024-02-21</td>
      <td>9.35</td>
      <td>4</td>
      <td>37.40</td>
      <td>1</td>
    </tr>
    <tr>
      <th>1</th>
      <td>34_PITMERDEN_5215</td>
      <td>34</td>
      <td>5215</td>
      <td>TGI Fridays Long Island Iced</td>
      <td>1.75L</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>8137</td>
      <td>2023-12-22</td>
      <td>2024-01-02</td>
      <td>2024-01-07</td>
      <td>2024-02-21</td>
      <td>9.41</td>
      <td>5</td>
      <td>47.05</td>
      <td>1</td>
    </tr>
    <tr>
      <th>2</th>
      <td>1_HARDERSFIELD_5255</td>
      <td>1</td>
      <td>5255</td>
      <td>TGI Fridays Ultimte Mudslide</td>
      <td>1.75L</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>8137</td>
      <td>2023-12-22</td>
      <td>2024-01-01</td>
      <td>2024-01-07</td>
      <td>2024-02-21</td>
      <td>9.35</td>
      <td>6</td>
      <td>56.10</td>
      <td>1</td>
    </tr>
    <tr>
      <th>3</th>
      <td>38_GOULCREST_5215</td>
      <td>38</td>
      <td>5215</td>
      <td>TGI Fridays Long Island Iced</td>
      <td>1.75L</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>8207</td>
      <td>2023-12-27</td>
      <td>2024-01-07</td>
      <td>2024-01-19</td>
      <td>2024-02-26</td>
      <td>9.41</td>
      <td>6</td>
      <td>56.46</td>
      <td>1</td>
    </tr>
    <tr>
      <th>4</th>
      <td>59_CLAETHORPES_5215</td>
      <td>59</td>
      <td>5215</td>
      <td>TGI Fridays Long Island Iced</td>
      <td>1.75L</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>8207</td>
      <td>2023-12-27</td>
      <td>2024-01-05</td>
      <td>2024-01-19</td>
      <td>2024-02-26</td>
      <td>9.41</td>
      <td>6</td>
      <td>56.46</td>
      <td>1</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>2187</th>
      <td>81_PEMBROKE_5215</td>
      <td>81</td>
      <td>5215</td>
      <td>TGI Fridays Long Island Iced</td>
      <td>1.75L</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>13595</td>
      <td>2024-12-20</td>
      <td>2024-12-29</td>
      <td>2025-01-04</td>
      <td>2025-02-10</td>
      <td>9.41</td>
      <td>6</td>
      <td>56.46</td>
      <td>1</td>
    </tr>
    <tr>
      <th>2188</th>
      <td>62_KILMARNOCK_5255</td>
      <td>62</td>
      <td>5255</td>
      <td>TGI Fridays Ultimte Mudslide</td>
      <td>1.75L</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>13595</td>
      <td>2024-12-20</td>
      <td>2024-12-28</td>
      <td>2025-01-04</td>
      <td>2025-02-10</td>
      <td>9.35</td>
      <td>5</td>
      <td>46.75</td>
      <td>1</td>
    </tr>
    <tr>
      <th>2189</th>
      <td>34_PITMERDEN_5215</td>
      <td>34</td>
      <td>5215</td>
      <td>TGI Fridays Long Island Iced</td>
      <td>1.75L</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>13595</td>
      <td>2024-12-20</td>
      <td>2024-12-28</td>
      <td>2025-01-04</td>
      <td>2025-02-10</td>
      <td>9.41</td>
      <td>5</td>
      <td>47.05</td>
      <td>1</td>
    </tr>
    <tr>
      <th>2190</th>
      <td>6_GOULCREST_5215</td>
      <td>6</td>
      <td>5215</td>
      <td>TGI Fridays Long Island Iced</td>
      <td>1.75L</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>13595</td>
      <td>2024-12-20</td>
      <td>2024-12-31</td>
      <td>2025-01-04</td>
      <td>2025-02-10</td>
      <td>9.41</td>
      <td>6</td>
      <td>56.46</td>
      <td>1</td>
    </tr>
    <tr>
      <th>2191</th>
      <td>35_HALIVAARA_5255</td>
      <td>35</td>
      <td>5255</td>
      <td>TGI Fridays Ultimte Mudslide</td>
      <td>1.75L</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>13595</td>
      <td>2024-12-20</td>
      <td>2024-12-27</td>
      <td>2025-01-04</td>
      <td>2025-02-10</td>
      <td>9.35</td>
      <td>5</td>
      <td>46.75</td>
      <td>1</td>
    </tr>
  </tbody>
</table>
<p>2192 rows × 16 columns</p>
</div>




```python
purchase_prices = pd.read_sql_query("select * from purchase_prices where VendorNumber = 4466", conn)
purchase_prices
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Brand</th>
      <th>Description</th>
      <th>Price</th>
      <th>Size</th>
      <th>Volume</th>
      <th>Classification</th>
      <th>PurchasePrice</th>
      <th>VendorNumber</th>
      <th>VendorName</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>5215</td>
      <td>TGI Fridays Long Island Iced</td>
      <td>12.99</td>
      <td>1750mL</td>
      <td>1750</td>
      <td>1</td>
      <td>9.41</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
    </tr>
    <tr>
      <th>1</th>
      <td>5255</td>
      <td>TGI Fridays Ultimte Mudslide</td>
      <td>12.99</td>
      <td>1750mL</td>
      <td>1750</td>
      <td>1</td>
      <td>9.35</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
    </tr>
    <tr>
      <th>2</th>
      <td>3140</td>
      <td>TGI Fridays Orange Dream</td>
      <td>14.99</td>
      <td>1750mL</td>
      <td>1750</td>
      <td>1</td>
      <td>11.19</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
    </tr>
  </tbody>
</table>
</div>




```python
vendor_invoice = pd.read_sql_query("select * from vendor_invoice where VendorNumber = 4466", conn)
vendor_invoice
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>VendorNumber</th>
      <th>VendorName</th>
      <th>InvoiceDate</th>
      <th>PONumber</th>
      <th>PODate</th>
      <th>PayDate</th>
      <th>Quantity</th>
      <th>Dollars</th>
      <th>Freight</th>
      <th>Approval</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-01-07</td>
      <td>8137</td>
      <td>2023-12-22</td>
      <td>2024-02-21</td>
      <td>15</td>
      <td>140.55</td>
      <td>8.57</td>
      <td>None</td>
    </tr>
    <tr>
      <th>1</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-01-19</td>
      <td>8207</td>
      <td>2023-12-27</td>
      <td>2024-02-26</td>
      <td>335</td>
      <td>3142.33</td>
      <td>16.97</td>
      <td>None</td>
    </tr>
    <tr>
      <th>2</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-01-18</td>
      <td>8307</td>
      <td>2024-01-03</td>
      <td>2024-02-18</td>
      <td>41</td>
      <td>383.35</td>
      <td>1.99</td>
      <td>None</td>
    </tr>
    <tr>
      <th>3</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-01-27</td>
      <td>8469</td>
      <td>2024-01-14</td>
      <td>2024-03-11</td>
      <td>72</td>
      <td>673.20</td>
      <td>3.30</td>
      <td>None</td>
    </tr>
    <tr>
      <th>4</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-02-04</td>
      <td>8532</td>
      <td>2024-01-19</td>
      <td>2024-03-15</td>
      <td>79</td>
      <td>740.21</td>
      <td>3.48</td>
      <td>None</td>
    </tr>
    <tr>
      <th>5</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-02-09</td>
      <td>8604</td>
      <td>2024-01-24</td>
      <td>2024-03-15</td>
      <td>347</td>
      <td>3261.37</td>
      <td>17.61</td>
      <td>None</td>
    </tr>
    <tr>
      <th>6</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-02-17</td>
      <td>8793</td>
      <td>2024-02-05</td>
      <td>2024-04-02</td>
      <td>72</td>
      <td>675.36</td>
      <td>3.17</td>
      <td>None</td>
    </tr>
    <tr>
      <th>7</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-03-01</td>
      <td>8892</td>
      <td>2024-02-12</td>
      <td>2024-03-28</td>
      <td>117</td>
      <td>1096.05</td>
      <td>5.15</td>
      <td>None</td>
    </tr>
    <tr>
      <th>8</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-03-07</td>
      <td>8995</td>
      <td>2024-02-19</td>
      <td>2024-04-02</td>
      <td>129</td>
      <td>1209.27</td>
      <td>5.44</td>
      <td>None</td>
    </tr>
    <tr>
      <th>9</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-03-12</td>
      <td>9033</td>
      <td>2024-02-22</td>
      <td>2024-04-16</td>
      <td>147</td>
      <td>1377.87</td>
      <td>6.61</td>
      <td>None</td>
    </tr>
    <tr>
      <th>10</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-03-16</td>
      <td>9180</td>
      <td>2024-03-03</td>
      <td>2024-04-19</td>
      <td>211</td>
      <td>1979.33</td>
      <td>9.50</td>
      <td>None</td>
    </tr>
    <tr>
      <th>11</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-03-23</td>
      <td>9244</td>
      <td>2024-03-08</td>
      <td>2024-04-21</td>
      <td>161</td>
      <td>1510.69</td>
      <td>6.95</td>
      <td>None</td>
    </tr>
    <tr>
      <th>12</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-03-31</td>
      <td>9371</td>
      <td>2024-03-17</td>
      <td>2024-05-13</td>
      <td>176</td>
      <td>1649.20</td>
      <td>8.91</td>
      <td>None</td>
    </tr>
    <tr>
      <th>13</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-04-09</td>
      <td>9491</td>
      <td>2024-03-24</td>
      <td>2024-05-08</td>
      <td>215</td>
      <td>2016.43</td>
      <td>10.08</td>
      <td>None</td>
    </tr>
    <tr>
      <th>14</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-04-17</td>
      <td>9583</td>
      <td>2024-03-31</td>
      <td>2024-05-12</td>
      <td>110</td>
      <td>1035.10</td>
      <td>5.69</td>
      <td>None</td>
    </tr>
    <tr>
      <th>15</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-04-20</td>
      <td>9639</td>
      <td>2024-04-04</td>
      <td>2024-06-04</td>
      <td>515</td>
      <td>5323.01</td>
      <td>25.02</td>
      <td>None</td>
    </tr>
    <tr>
      <th>16</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-04-29</td>
      <td>9800</td>
      <td>2024-04-15</td>
      <td>2024-06-07</td>
      <td>275</td>
      <td>2775.01</td>
      <td>13.60</td>
      <td>None</td>
    </tr>
    <tr>
      <th>17</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-05-09</td>
      <td>9886</td>
      <td>2024-04-21</td>
      <td>2024-06-12</td>
      <td>312</td>
      <td>3050.86</td>
      <td>13.73</td>
      <td>None</td>
    </tr>
    <tr>
      <th>18</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-05-14</td>
      <td>9999</td>
      <td>2024-04-29</td>
      <td>2024-06-26</td>
      <td>310</td>
      <td>3117.82</td>
      <td>14.97</td>
      <td>None</td>
    </tr>
    <tr>
      <th>19</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-05-16</td>
      <td>10095</td>
      <td>2024-05-06</td>
      <td>2024-06-27</td>
      <td>215</td>
      <td>2123.01</td>
      <td>11.46</td>
      <td>None</td>
    </tr>
    <tr>
      <th>20</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-05-28</td>
      <td>10169</td>
      <td>2024-05-11</td>
      <td>2024-07-04</td>
      <td>327</td>
      <td>3298.55</td>
      <td>15.83</td>
      <td>None</td>
    </tr>
    <tr>
      <th>21</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-06-04</td>
      <td>10257</td>
      <td>2024-05-17</td>
      <td>2024-07-08</td>
      <td>376</td>
      <td>3708.18</td>
      <td>20.39</td>
      <td>None</td>
    </tr>
    <tr>
      <th>22</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-06-12</td>
      <td>10346</td>
      <td>2024-05-23</td>
      <td>2024-07-20</td>
      <td>640</td>
      <td>6458.38</td>
      <td>29.71</td>
      <td>None</td>
    </tr>
    <tr>
      <th>23</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-06-17</td>
      <td>10445</td>
      <td>2024-05-30</td>
      <td>2024-07-19</td>
      <td>288</td>
      <td>2937.56</td>
      <td>15.86</td>
      <td>None</td>
    </tr>
    <tr>
      <th>24</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-06-22</td>
      <td>10600</td>
      <td>2024-06-09</td>
      <td>2024-08-01</td>
      <td>308</td>
      <td>3213.28</td>
      <td>17.03</td>
      <td>None</td>
    </tr>
    <tr>
      <th>25</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-06-29</td>
      <td>10695</td>
      <td>2024-06-16</td>
      <td>2024-08-12</td>
      <td>143</td>
      <td>1585.75</td>
      <td>8.09</td>
      <td>None</td>
    </tr>
    <tr>
      <th>26</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-07-09</td>
      <td>10777</td>
      <td>2024-06-22</td>
      <td>2024-08-15</td>
      <td>18</td>
      <td>179.88</td>
      <td>0.99</td>
      <td>None</td>
    </tr>
    <tr>
      <th>27</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-07-08</td>
      <td>10836</td>
      <td>2024-06-25</td>
      <td>2024-08-14</td>
      <td>8</td>
      <td>85.96</td>
      <td>0.43</td>
      <td>None</td>
    </tr>
    <tr>
      <th>28</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-07-11</td>
      <td>10969</td>
      <td>2024-06-29</td>
      <td>2024-08-18</td>
      <td>94</td>
      <td>993.12</td>
      <td>5.06</td>
      <td>None</td>
    </tr>
    <tr>
      <th>29</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-07-19</td>
      <td>11085</td>
      <td>2024-07-06</td>
      <td>2024-09-04</td>
      <td>601</td>
      <td>5883.09</td>
      <td>31.18</td>
      <td>None</td>
    </tr>
    <tr>
      <th>30</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-07-26</td>
      <td>11187</td>
      <td>2024-07-14</td>
      <td>2024-08-26</td>
      <td>1535</td>
      <td>15406.69</td>
      <td>77.03</td>
      <td>None</td>
    </tr>
    <tr>
      <th>31</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-08-03</td>
      <td>11244</td>
      <td>2024-07-18</td>
      <td>2024-09-04</td>
      <td>266</td>
      <td>2888.22</td>
      <td>15.31</td>
      <td>None</td>
    </tr>
    <tr>
      <th>32</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-08-11</td>
      <td>11362</td>
      <td>2024-07-26</td>
      <td>2024-09-24</td>
      <td>206</td>
      <td>2171.64</td>
      <td>11.08</td>
      <td>None</td>
    </tr>
    <tr>
      <th>33</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-08-18</td>
      <td>11489</td>
      <td>2024-08-04</td>
      <td>2024-09-16</td>
      <td>768</td>
      <td>7292.98</td>
      <td>37.92</td>
      <td>None</td>
    </tr>
    <tr>
      <th>34</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-08-24</td>
      <td>11540</td>
      <td>2024-08-08</td>
      <td>2024-10-02</td>
      <td>1207</td>
      <td>12242.43</td>
      <td>64.88</td>
      <td>None</td>
    </tr>
    <tr>
      <th>35</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-09-02</td>
      <td>11716</td>
      <td>2024-08-19</td>
      <td>2024-09-29</td>
      <td>433</td>
      <td>4334.43</td>
      <td>20.37</td>
      <td>None</td>
    </tr>
    <tr>
      <th>36</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-09-12</td>
      <td>11771</td>
      <td>2024-08-23</td>
      <td>2024-10-11</td>
      <td>370</td>
      <td>3640.18</td>
      <td>18.20</td>
      <td>None</td>
    </tr>
    <tr>
      <th>37</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-09-20</td>
      <td>11901</td>
      <td>2024-09-01</td>
      <td>2024-10-30</td>
      <td>358</td>
      <td>3626.74</td>
      <td>16.32</td>
      <td>None</td>
    </tr>
    <tr>
      <th>38</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-09-25</td>
      <td>11993</td>
      <td>2024-09-07</td>
      <td>2024-10-23</td>
      <td>233</td>
      <td>2264.85</td>
      <td>12.23</td>
      <td>None</td>
    </tr>
    <tr>
      <th>39</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-10-01</td>
      <td>12125</td>
      <td>2024-09-16</td>
      <td>2024-11-07</td>
      <td>284</td>
      <td>2813.46</td>
      <td>15.47</td>
      <td>None</td>
    </tr>
    <tr>
      <th>40</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-10-08</td>
      <td>12235</td>
      <td>2024-09-23</td>
      <td>2024-11-20</td>
      <td>258</td>
      <td>2592.08</td>
      <td>11.92</td>
      <td>None</td>
    </tr>
    <tr>
      <th>41</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-10-09</td>
      <td>12253</td>
      <td>2024-09-23</td>
      <td>2024-11-14</td>
      <td>1</td>
      <td>11.19</td>
      <td>0.05</td>
      <td>None</td>
    </tr>
    <tr>
      <th>42</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-10-12</td>
      <td>12321</td>
      <td>2024-09-26</td>
      <td>2024-11-19</td>
      <td>172</td>
      <td>1685.98</td>
      <td>7.59</td>
      <td>None</td>
    </tr>
    <tr>
      <th>43</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-10-20</td>
      <td>12466</td>
      <td>2024-10-05</td>
      <td>2024-11-26</td>
      <td>280</td>
      <td>2798.60</td>
      <td>14.55</td>
      <td>None</td>
    </tr>
    <tr>
      <th>44</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-10-27</td>
      <td>12515</td>
      <td>2024-10-09</td>
      <td>2024-11-30</td>
      <td>178</td>
      <td>1763.28</td>
      <td>8.64</td>
      <td>None</td>
    </tr>
    <tr>
      <th>45</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-11-07</td>
      <td>12702</td>
      <td>2024-10-21</td>
      <td>2024-12-11</td>
      <td>183</td>
      <td>1812.77</td>
      <td>8.70</td>
      <td>None</td>
    </tr>
    <tr>
      <th>46</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-11-12</td>
      <td>12752</td>
      <td>2024-10-25</td>
      <td>2024-12-11</td>
      <td>216</td>
      <td>2156.16</td>
      <td>10.57</td>
      <td>None</td>
    </tr>
    <tr>
      <th>47</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-11-20</td>
      <td>12828</td>
      <td>2024-10-30</td>
      <td>2024-12-18</td>
      <td>262</td>
      <td>2597.36</td>
      <td>12.99</td>
      <td>None</td>
    </tr>
    <tr>
      <th>48</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-11-27</td>
      <td>12929</td>
      <td>2024-11-06</td>
      <td>2025-01-04</td>
      <td>270</td>
      <td>2622.32</td>
      <td>12.85</td>
      <td>None</td>
    </tr>
    <tr>
      <th>49</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-11-28</td>
      <td>13092</td>
      <td>2024-11-16</td>
      <td>2024-12-30</td>
      <td>209</td>
      <td>2036.17</td>
      <td>11.20</td>
      <td>None</td>
    </tr>
    <tr>
      <th>50</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-12-06</td>
      <td>13134</td>
      <td>2024-11-20</td>
      <td>2025-01-18</td>
      <td>305</td>
      <td>3018.89</td>
      <td>15.70</td>
      <td>None</td>
    </tr>
    <tr>
      <th>51</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-12-16</td>
      <td>13254</td>
      <td>2024-11-28</td>
      <td>2025-01-13</td>
      <td>262</td>
      <td>2530.36</td>
      <td>11.39</td>
      <td>None</td>
    </tr>
    <tr>
      <th>52</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-12-26</td>
      <td>13432</td>
      <td>2024-12-09</td>
      <td>2025-01-27</td>
      <td>231</td>
      <td>2263.43</td>
      <td>11.32</td>
      <td>None</td>
    </tr>
    <tr>
      <th>53</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2024-12-30</td>
      <td>13483</td>
      <td>2024-12-13</td>
      <td>2025-02-11</td>
      <td>221</td>
      <td>2178.27</td>
      <td>11.33</td>
      <td>None</td>
    </tr>
    <tr>
      <th>54</th>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
      <td>2025-01-09</td>
      <td>13627</td>
      <td>2024-12-22</td>
      <td>2025-02-05</td>
      <td>413</td>
      <td>3985.03</td>
      <td>19.53</td>
      <td>None</td>
    </tr>
  </tbody>
</table>
</div>




```python
sales = pd.read_sql_query("select * from sales where VendorNo = 4466", conn)
sales
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>InventoryId</th>
      <th>Store</th>
      <th>Brand</th>
      <th>Description</th>
      <th>Size</th>
      <th>SalesQuantity</th>
      <th>SalesDollars</th>
      <th>SalesPrice</th>
      <th>SalesDate</th>
      <th>Volume</th>
      <th>Classification</th>
      <th>ExciseTax</th>
      <th>VendorNo</th>
      <th>VendorName</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1_HARDERSFIELD_5215</td>
      <td>1</td>
      <td>5215</td>
      <td>TGI Fridays Long Island Iced</td>
      <td>1.75L</td>
      <td>1</td>
      <td>12.99</td>
      <td>12.99</td>
      <td>2024-01-09</td>
      <td>1750.0</td>
      <td>1</td>
      <td>1.84</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1_HARDERSFIELD_5215</td>
      <td>1</td>
      <td>5215</td>
      <td>TGI Fridays Long Island Iced</td>
      <td>1.75L</td>
      <td>1</td>
      <td>12.99</td>
      <td>12.99</td>
      <td>2024-01-12</td>
      <td>1750.0</td>
      <td>1</td>
      <td>1.84</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
    </tr>
    <tr>
      <th>2</th>
      <td>1_HARDERSFIELD_5215</td>
      <td>1</td>
      <td>5215</td>
      <td>TGI Fridays Long Island Iced</td>
      <td>1.75L</td>
      <td>1</td>
      <td>12.99</td>
      <td>12.99</td>
      <td>2024-01-15</td>
      <td>1750.0</td>
      <td>1</td>
      <td>1.84</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
    </tr>
    <tr>
      <th>3</th>
      <td>1_HARDERSFIELD_5215</td>
      <td>1</td>
      <td>5215</td>
      <td>TGI Fridays Long Island Iced</td>
      <td>1.75L</td>
      <td>1</td>
      <td>12.99</td>
      <td>12.99</td>
      <td>2024-01-21</td>
      <td>1750.0</td>
      <td>1</td>
      <td>1.84</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
    </tr>
    <tr>
      <th>4</th>
      <td>1_HARDERSFIELD_5215</td>
      <td>1</td>
      <td>5215</td>
      <td>TGI Fridays Long Island Iced</td>
      <td>1.75L</td>
      <td>1</td>
      <td>12.99</td>
      <td>12.99</td>
      <td>2024-01-23</td>
      <td>1750.0</td>
      <td>1</td>
      <td>1.84</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>18901</th>
      <td>9_BLACKPOOL_5215</td>
      <td>9</td>
      <td>5215</td>
      <td>TGI Fridays Long Island Iced</td>
      <td>1.75L</td>
      <td>1</td>
      <td>12.99</td>
      <td>12.99</td>
      <td>2024-12-21</td>
      <td>1750.0</td>
      <td>1</td>
      <td>1.84</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
    </tr>
    <tr>
      <th>18902</th>
      <td>9_BLACKPOOL_5255</td>
      <td>9</td>
      <td>5255</td>
      <td>TGI Fridays Ultimte Mudslide</td>
      <td>1.75L</td>
      <td>1</td>
      <td>12.99</td>
      <td>12.99</td>
      <td>2024-12-02</td>
      <td>1750.0</td>
      <td>1</td>
      <td>1.84</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
    </tr>
    <tr>
      <th>18903</th>
      <td>9_BLACKPOOL_5255</td>
      <td>9</td>
      <td>5255</td>
      <td>TGI Fridays Ultimte Mudslide</td>
      <td>1.75L</td>
      <td>1</td>
      <td>12.99</td>
      <td>12.99</td>
      <td>2024-12-09</td>
      <td>1750.0</td>
      <td>1</td>
      <td>1.84</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
    </tr>
    <tr>
      <th>18904</th>
      <td>9_BLACKPOOL_5255</td>
      <td>9</td>
      <td>5255</td>
      <td>TGI Fridays Ultimte Mudslide</td>
      <td>1.75L</td>
      <td>1</td>
      <td>12.99</td>
      <td>12.99</td>
      <td>2024-12-23</td>
      <td>1750.0</td>
      <td>1</td>
      <td>1.84</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
    </tr>
    <tr>
      <th>18905</th>
      <td>9_BLACKPOOL_5255</td>
      <td>9</td>
      <td>5255</td>
      <td>TGI Fridays Ultimte Mudslide</td>
      <td>1.75L</td>
      <td>1</td>
      <td>12.99</td>
      <td>12.99</td>
      <td>2024-12-31</td>
      <td>1750.0</td>
      <td>1</td>
      <td>1.84</td>
      <td>4466</td>
      <td>AMERICAN VINTAGE BEVERAGE</td>
    </tr>
  </tbody>
</table>
<p>18906 rows × 14 columns</p>
</div>




```python
purchases.groupby(['Brand', 'PurchasePrice'])[['Quantity', 'Dollars']].sum()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th></th>
      <th>Quantity</th>
      <th>Dollars</th>
    </tr>
    <tr>
      <th>Brand</th>
      <th>PurchasePrice</th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>3140</th>
      <th>11.19</th>
      <td>4640</td>
      <td>51921.60</td>
    </tr>
    <tr>
      <th>5215</th>
      <th>9.41</th>
      <td>4923</td>
      <td>46325.43</td>
    </tr>
    <tr>
      <th>5255</th>
      <th>9.35</th>
      <td>6215</td>
      <td>58110.25</td>
    </tr>
  </tbody>
</table>
</div>




```python
vendor_invoice.columns
```




    Index(['VendorNumber', 'VendorName', 'InvoiceDate', 'PONumber', 'PODate',
           'PayDate', 'Quantity', 'Dollars', 'Freight', 'Approval'],
          dtype='object')




```python
purchases.columns
```




    Index(['InventoryId', 'Store', 'Brand', 'Description', 'Size', 'VendorNumber',
           'VendorName', 'PONumber', 'PODate', 'ReceivingDate', 'InvoiceDate',
           'PayDate', 'PurchasePrice', 'Quantity', 'Dollars', 'Classification'],
          dtype='object')




```python
purchase_prices.columns
```




    Index(['Brand', 'Description', 'Price', 'Size', 'Volume', 'Classification',
           'PurchasePrice', 'VendorNumber', 'VendorName'],
          dtype='object')




```python
sales.columns
```




    Index(['InventoryId', 'Store', 'Brand', 'Description', 'Size', 'SalesQuantity',
           'SalesDollars', 'SalesPrice', 'SalesDate', 'Volume', 'Classification',
           'ExciseTax', 'VendorNo', 'VendorName'],
          dtype='object')




```python
import time
start = time.time()
final_table = pd.read_sql_query("""
WITH FreightSummary AS(
    SELECT
        VendorNumber,
        SUM(Freight) AS FreightCost 
    FROM vendor_invoice 
    GROUP BY VendorNumber
),

PurchasesSummary AS(
    SELECT 
        p.VendorNumber,
        p.VendorName,
        p.Brand,
        p.Description,
        p.PurchasePrice,
        pp.Volume,
        pp.Price AS ActualPrice,
        SUM(p.Quantity) AS TotalPurchaseQuantity,
        SUM(p.Dollars) AS TotalPurchaseDollars
    FROM purchases p
    JOIN purchase_prices pp
        ON p.Brand = pp.Brand
    WHERE p.PurchasePrice > 0
    GROUP BY p.VendorNumber, p.VendorName, p.Brand, p.Description, p.PurchasePrice, pp.Price, pp.Volume
),

SalesSummary AS(
    SELECT
        VendorNo,
        Brand,
        SUM(SalesQuantity) AS TotalSalesQuantity,
        SUM(SalesDollars) AS TotalSalesDollars,
        SUM(SalesPrice) AS TotalSalesPrice,   -- ✅ fixed alias
        SUM(ExciseTax) AS TotalExciseTax
    FROM sales
    GROUP BY VendorNo, Brand
)

SELECT
    ps.VendorNumber,
    ps.VendorName,
    ps.Brand,
    ps.Description,
    ps.ActualPrice,
    ps.PurchasePrice,
    ps.Volume,
    ps.TotalPurchaseQuantity,
    ps.TotalPurchaseDollars,
    ss.TotalSalesQuantity,
    ss.TotalSalesDollars,
    ss.TotalSalesPrice,
    ss.TotalExciseTax,
    fs.FreightCost
FROM PurchasesSummary ps
LEFT JOIN SalesSummary ss
    ON ps.VendorNumber = ss.VendorNo
   AND ps.Brand = ss.Brand
LEFT JOIN FreightSummary fs
    ON ps.VendorNumber = fs.VendorNumber
ORDER BY ps.TotalPurchaseDollars;
""",conn)
end = time.time()
print("timeTake: ", end - start);
final_table
```

    timeTake:  155.33471703529358
    




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>VendorNumber</th>
      <th>VendorName</th>
      <th>Brand</th>
      <th>Description</th>
      <th>ActualPrice</th>
      <th>PurchasePrice</th>
      <th>Volume</th>
      <th>TotalPurchaseQuantity</th>
      <th>TotalPurchaseDollars</th>
      <th>TotalSalesQuantity</th>
      <th>TotalSalesDollars</th>
      <th>TotalSalesPrice</th>
      <th>TotalExciseTax</th>
      <th>FreightCost</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>7245</td>
      <td>PROXIMO SPIRITS INC.</td>
      <td>3065</td>
      <td>Three Olives Grape Vodka</td>
      <td>0.99</td>
      <td>0.71</td>
      <td>50</td>
      <td>1</td>
      <td>0.71</td>
      <td>172.0</td>
      <td>170.28</td>
      <td>67.32</td>
      <td>8.92</td>
      <td>38994.78</td>
    </tr>
    <tr>
      <th>1</th>
      <td>3960</td>
      <td>DIAGEO NORTH AMERICA INC</td>
      <td>6127</td>
      <td>The Club Strawbry Margarita</td>
      <td>1.99</td>
      <td>1.47</td>
      <td>200</td>
      <td>1</td>
      <td>1.47</td>
      <td>144.0</td>
      <td>286.56</td>
      <td>155.22</td>
      <td>30.24</td>
      <td>257032.07</td>
    </tr>
    <tr>
      <th>2</th>
      <td>3924</td>
      <td>HEAVEN HILL DISTILLERIES</td>
      <td>9123</td>
      <td>Deep Eddy Vodka</td>
      <td>0.99</td>
      <td>0.74</td>
      <td>50</td>
      <td>2</td>
      <td>1.48</td>
      <td>4.0</td>
      <td>3.96</td>
      <td>1.98</td>
      <td>0.20</td>
      <td>14069.87</td>
    </tr>
    <tr>
      <th>3</th>
      <td>8004</td>
      <td>SAZERAC CO INC</td>
      <td>5683</td>
      <td>Dr McGillicuddy's Apple Pie</td>
      <td>0.49</td>
      <td>0.39</td>
      <td>50</td>
      <td>6</td>
      <td>2.34</td>
      <td>268.0</td>
      <td>131.32</td>
      <td>2.94</td>
      <td>14.08</td>
      <td>50293.62</td>
    </tr>
    <tr>
      <th>4</th>
      <td>9815</td>
      <td>WINE GROUP INC</td>
      <td>8527</td>
      <td>Concannon Glen Ellen Wh Zin</td>
      <td>4.99</td>
      <td>1.32</td>
      <td>750</td>
      <td>2</td>
      <td>2.64</td>
      <td>10.0</td>
      <td>31.90</td>
      <td>21.92</td>
      <td>1.10</td>
      <td>27100.41</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>10687</th>
      <td>3960</td>
      <td>DIAGEO NORTH AMERICA INC</td>
      <td>3545</td>
      <td>Ketel One Vodka</td>
      <td>29.99</td>
      <td>21.89</td>
      <td>1750</td>
      <td>138109</td>
      <td>3023206.01</td>
      <td>271676.0</td>
      <td>8446215.24</td>
      <td>1091556.56</td>
      <td>499175.66</td>
      <td>257032.07</td>
    </tr>
    <tr>
      <th>10688</th>
      <td>3960</td>
      <td>DIAGEO NORTH AMERICA INC</td>
      <td>4261</td>
      <td>Capt Morgan Spiced Rum</td>
      <td>22.99</td>
      <td>16.17</td>
      <td>1750</td>
      <td>201682</td>
      <td>3261197.94</td>
      <td>400824.0</td>
      <td>8951945.76</td>
      <td>840100.02</td>
      <td>736485.60</td>
      <td>257032.07</td>
    </tr>
    <tr>
      <th>10689</th>
      <td>17035</td>
      <td>PERNOD RICARD USA</td>
      <td>8068</td>
      <td>Absolut 80 Proof</td>
      <td>24.99</td>
      <td>18.24</td>
      <td>1750</td>
      <td>187407</td>
      <td>3418303.68</td>
      <td>374280.0</td>
      <td>9076241.20</td>
      <td>922280.30</td>
      <td>687708.14</td>
      <td>123780.22</td>
    </tr>
    <tr>
      <th>10690</th>
      <td>4425</td>
      <td>MARTIGNETTI COMPANIES</td>
      <td>3405</td>
      <td>Tito's Handmade Vodka</td>
      <td>28.99</td>
      <td>23.19</td>
      <td>1750</td>
      <td>164038</td>
      <td>3804041.22</td>
      <td>320494.0</td>
      <td>9638146.98</td>
      <td>1123024.74</td>
      <td>588877.32</td>
      <td>144929.24</td>
    </tr>
    <tr>
      <th>10691</th>
      <td>1128</td>
      <td>BROWN-FORMAN CORP</td>
      <td>1233</td>
      <td>Jack Daniels No 7 Black</td>
      <td>36.99</td>
      <td>26.27</td>
      <td>1750</td>
      <td>145080</td>
      <td>3811251.60</td>
      <td>284098.0</td>
      <td>10203839.02</td>
      <td>1345638.62</td>
      <td>521998.40</td>
      <td>68601.68</td>
    </tr>
  </tbody>
</table>
<p>10692 rows × 14 columns</p>
</div>




```python

```
