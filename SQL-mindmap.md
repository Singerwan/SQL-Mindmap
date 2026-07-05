# SQL
## Automatic
### Python
#### Mysql
#### SQL Server
### Excel .
#### SQL Server

# DQL 
## 6 Clauses<br>syntax
### <table border="1" class="dataframe"><thead><tr style="text-align: center;"><th>select</th><th>from</th><th>where</th><th>group by</th><th>having</th><th>order by</th></tr></thead><tbody><tr><td>agg (col1), col2</td><td>tabel</td><td>cond|&rarr;|filter</td><td>col1</td><td>cond|&rarr;|filter</td><td>desc | asc</td></tr><tr><td>case</td><td>subquery</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td></tr><tr><td>window function</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td></tr><tr><td>*</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>sorting</td></tr></tbody></table>
## 6 Clauses
### 5️⃣SELECT ⌛&emsp;&ensp;&nbsp;
#### case end
##### case<br>&emsp;&emsp; when cond then value<br><br>&emsp;&emsp; -----------------------------<br>end
#### <span style="background-color:cyan;color:indigo;font-weight:bold">subquery</span>
#### agg numerical data<br>rolling running 
##### GROUP BY consolidate catagorical data into groups
##### OVER🏠 Window Function<br>&emsp;(PARTITION BY COLN<BR>&emsp;ORDER BY COLN <BR>&emsp;ROWS BETWEEN 1 preceding and current row)
##### df.rolling(3)|df.cumsum() -cum--<br>3 &rarr;window=3
#### distinct coln
#### top 3 coln
#### case query
#### RANK 
##### df.rank()
###### df['coln'].rank(axis=0, method='average', numeric_only=False, <br>na_option='keep', ascending=True, pct=False)
##### example
###### rank the orders based on their sales from highest to lowest
##### syntax
###### select col rank() over(order by col desc) as ncolname
##### percentage
###### <= &emsp;&nbsp;
* cume_dist()
###### <&nbsp;&nbsp; &emsp;&nbsp;
* percent_rank()
##### integer
###### = ✅tie✅
* row_number()-unique 
###### ↓ ❌tie❌ 
* ✅gap✅ rank()
* ✅gap✅ dense_rank()
* ❌gap❌ ntile(n)
### 1️⃣FROM&emsp; 📅&ensp;&nbsp;&nbsp;&nbsp;&ensp;
#### <span style="background-color:cyan;color:indigo;font-weight:bold">subquery</span>
#### Join 
### 2️⃣WHERE ⌛&emsp;&emsp;
#### <span style="background-color:cyan;color:indigo;font-weight:bold">subquery</span>
#### condtion
### 3️⃣GROUP BY👩‍👩‍👧‍👧 &nbsp;&nbsp;
#### catgorical data
### 4️⃣HAVING ⌛&ensp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
#### <span style="background-color:cyan;color:indigo;font-weight:bold">subquery</span>
#### a specific group
### 6️⃣ORDERE BY📶
#### sort

# DDL
# DML
