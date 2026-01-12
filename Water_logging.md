```python
import pandas as pd 
import matplotlib.pyplot as plt
import seaborn as sns
import warnings #Stop warning error in Labraries.
warnings.filterwarnings("ignore")
# import Labraries in jupyter notebook.
```


```python
delhi = pd.read_csv("loctaion.csv")
#Genrate DataFrame......

delhi.dropna(inplace = True)
#Clean all NaN Value in Dataset Using dropna().
```


```python
delhi.head()
#Show first five value in Dataset Using head().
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
      <th>Sl. No.</th>
      <th>Name of the Road</th>
      <th>Specific location</th>
      <th>Date</th>
      <th>Frequency</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1.</td>
      <td>Africa Avenue Road</td>
      <td>Both carriageway Madhav Rao Schindia Marg</td>
      <td>01.09.2021</td>
      <td>1.0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2.</td>
      <td>Akbar Road</td>
      <td>C-Hexagon, Akbar Road</td>
      <td>28.07.2021</td>
      <td>1.0</td>
    </tr>
    <tr>
      <th>4</th>
      <td>3.</td>
      <td>Anuvrat Marg</td>
      <td>Lado Sarai towards City Hospital</td>
      <td>13.07.2021</td>
      <td>1.0</td>
    </tr>
    <tr>
      <th>6</th>
      <td>4.</td>
      <td>Anuvrat Marg</td>
      <td>Near 100 Foota Road</td>
      <td>01.09.2021</td>
      <td>1.0</td>
    </tr>
    <tr>
      <th>8</th>
      <td>5.</td>
      <td>Ashok Vihar Road</td>
      <td>Near Bartan Market towards Ashok Vihar</td>
      <td>11.09.2021</td>
      <td>1.0</td>
    </tr>
  </tbody>
</table>
</div>




```python
from geopy.geocoders import Nominatim
import time

# geopy a tool and provide service(geocoders)
# geocoding engine use OpenStreetMap (OSM).
# nominatim library access location and find the Longitude and Latitude.
```


```python
geolocator = Nominatim(user_agent="waterlogging_project")
# this is locator object will tell to OpenStreetMap.
```


```python
def get_lat_lon(place):
    try:
        location = geolocator.geocode(place + ", Delhi")
        time.sleep(1)
        if location:
            return location.latitude, location.longitude
        else:
            return None, None
    except:
        return None, None
        
# They forward a place and after recive the latitude and longitude,
# If they not find that return none value.
```


```python
delhi = delhi.copy()

delhi[["Latitude", "Longitude"]] = delhi[
    "Name of the Road"
].apply(lambda x: pd.Series(get_lat_lon(x)))

# We created a copy of the dataframe to avoid chained assignment issues.  delhi = delhi.copy()
# We take value of the columns which we have to get place. 
# Lambda is a function which is give places.
```


```python
delhi["Latitude"].fillna(delhi["Latitude"].mean(), inplace=True)
delhi["Longitude"].fillna(delhi["Longitude"].mean(), inplace=True)
```


```python
delhi
# New dataset with a Latitude and Longitude.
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
      <th>Sl. No.</th>
      <th>Name of the Road</th>
      <th>Specific location</th>
      <th>Date</th>
      <th>Frequency</th>
      <th>Latitude</th>
      <th>Longitude</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1.</td>
      <td>Africa Avenue Road</td>
      <td>Both carriageway Madhav Rao Schindia Marg</td>
      <td>01.09.2021</td>
      <td>1.0</td>
      <td>28.434238</td>
      <td>77.300196</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2.</td>
      <td>Akbar Road</td>
      <td>C-Hexagon, Akbar Road</td>
      <td>28.07.2021</td>
      <td>1.0</td>
      <td>28.602655</td>
      <td>77.208271</td>
    </tr>
    <tr>
      <th>4</th>
      <td>3.</td>
      <td>Anuvrat Marg</td>
      <td>Lado Sarai towards City Hospital</td>
      <td>13.07.2021</td>
      <td>1.0</td>
      <td>28.516210</td>
      <td>77.188212</td>
    </tr>
    <tr>
      <th>6</th>
      <td>4.</td>
      <td>Anuvrat Marg</td>
      <td>Near 100 Foota Road</td>
      <td>01.09.2021</td>
      <td>1.0</td>
      <td>28.516210</td>
      <td>77.188212</td>
    </tr>
    <tr>
      <th>8</th>
      <td>5.</td>
      <td>Ashok Vihar Road</td>
      <td>Near Bartan Market towards Ashok Vihar</td>
      <td>11.09.2021</td>
      <td>1.0</td>
      <td>28.684365</td>
      <td>77.166340</td>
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
    </tr>
    <tr>
      <th>457</th>
      <td>207.</td>
      <td>Jhilmil Industrial Area, Railway Road</td>
      <td>Kasturba Nagar Underpass</td>
      <td>21.08.2021</td>
      <td>1.0</td>
      <td>28.434238</td>
      <td>77.300196</td>
    </tr>
    <tr>
      <th>459</th>
      <td>208.</td>
      <td>--</td>
      <td>Monkey Bridge Saleemgarh</td>
      <td>21.08.2021</td>
      <td>1.0</td>
      <td>28.613895</td>
      <td>77.209006</td>
    </tr>
    <tr>
      <th>461</th>
      <td>209.</td>
      <td>--</td>
      <td>Okhla Mandi</td>
      <td>21.08.2021</td>
      <td>1.0</td>
      <td>28.613895</td>
      <td>77.209006</td>
    </tr>
    <tr>
      <th>463</th>
      <td>210.</td>
      <td>--</td>
      <td>Rithala Metro Station</td>
      <td>21.08.2021</td>
      <td>1.0</td>
      <td>28.613895</td>
      <td>77.209006</td>
    </tr>
    <tr>
      <th>465</th>
      <td>211.</td>
      <td>SSN Marg</td>
      <td>Y-Point Chattarpur</td>
      <td>21.08.2021</td>
      <td>1.0</td>
      <td>28.463810</td>
      <td>77.186289</td>
    </tr>
  </tbody>
</table>
<p>207 rows × 7 columns</p>
</div>




```python
complaints = delhi.groupby("Name of the Road")["Frequency"].sum().reset_index()
complaints
# Most Frequency come from Areas.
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
      <th>Name of the Road</th>
      <th>Frequency</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>--</td>
      <td>6.0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Africa Avenue Road</td>
      <td>1.0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Akbar Road</td>
      <td>1.0</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Anuvrat Marg</td>
      <td>2.0</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Ashok Vihar Road</td>
      <td>1.0</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>91</th>
      <td>Tyag Raj Marg</td>
      <td>1.0</td>
    </tr>
    <tr>
      <th>92</th>
      <td>Vandemataram Marg</td>
      <td>2.0</td>
    </tr>
    <tr>
      <th>93</th>
      <td>Veer Banda Bairagi Marg</td>
      <td>5.0</td>
    </tr>
    <tr>
      <th>94</th>
      <td>Vikas Marg</td>
      <td>2.0</td>
    </tr>
    <tr>
      <th>95</th>
      <td>Wazirabad Road</td>
      <td>8.0</td>
    </tr>
  </tbody>
</table>
<p>96 rows × 2 columns</p>
</div>




```python
q1 = complaints["Frequency"].quantile(0.4)
q3 = complaints["Frequency"].quantile(0.75)
```


```python
def complaint_risk(x):
    if x >= q3:
        return "High"
    elif x >= q1:
        return "Medium"
    else:
        return "Low"

# create a function given Risk Posibility Areas Name after check most Frequency.
```


```python
delhi["Complaint_Risk"] = delhi["Frequency"].apply(complaint_risk)
# Create complaint Risk column.
```


```python
delhi["Complaint_Risk"].value_counts()
# Find the total Complaints risk value.
```




    Complaint_Risk
    Medium    188
    High       19
    Name: count, dtype: int64




```python
delhi.head()
# New dataset after come complaints Risk Column.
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
      <th>Sl. No.</th>
      <th>Name of the Road</th>
      <th>Specific location</th>
      <th>Date</th>
      <th>Frequency</th>
      <th>Latitude</th>
      <th>Longitude</th>
      <th>Complaint_Risk</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1.</td>
      <td>Africa Avenue Road</td>
      <td>Both carriageway Madhav Rao Schindia Marg</td>
      <td>01.09.2021</td>
      <td>1.0</td>
      <td>28.434238</td>
      <td>77.300196</td>
      <td>Medium</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2.</td>
      <td>Akbar Road</td>
      <td>C-Hexagon, Akbar Road</td>
      <td>28.07.2021</td>
      <td>1.0</td>
      <td>28.602655</td>
      <td>77.208271</td>
      <td>Medium</td>
    </tr>
    <tr>
      <th>4</th>
      <td>3.</td>
      <td>Anuvrat Marg</td>
      <td>Lado Sarai towards City Hospital</td>
      <td>13.07.2021</td>
      <td>1.0</td>
      <td>28.516210</td>
      <td>77.188212</td>
      <td>Medium</td>
    </tr>
    <tr>
      <th>6</th>
      <td>4.</td>
      <td>Anuvrat Marg</td>
      <td>Near 100 Foota Road</td>
      <td>01.09.2021</td>
      <td>1.0</td>
      <td>28.516210</td>
      <td>77.188212</td>
      <td>Medium</td>
    </tr>
    <tr>
      <th>8</th>
      <td>5.</td>
      <td>Ashok Vihar Road</td>
      <td>Near Bartan Market towards Ashok Vihar</td>
      <td>11.09.2021</td>
      <td>1.0</td>
      <td>28.684365</td>
      <td>77.166340</td>
      <td>Medium</td>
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
    </tr>
    <tr>
      <th>457</th>
      <td>207.</td>
      <td>Jhilmil Industrial Area, Railway Road</td>
      <td>Kasturba Nagar Underpass</td>
      <td>21.08.2021</td>
      <td>1.0</td>
      <td>28.434238</td>
      <td>77.300196</td>
      <td>Medium</td>
    </tr>
    <tr>
      <th>459</th>
      <td>208.</td>
      <td>--</td>
      <td>Monkey Bridge Saleemgarh</td>
      <td>21.08.2021</td>
      <td>1.0</td>
      <td>28.613895</td>
      <td>77.209006</td>
      <td>Medium</td>
    </tr>
    <tr>
      <th>461</th>
      <td>209.</td>
      <td>--</td>
      <td>Okhla Mandi</td>
      <td>21.08.2021</td>
      <td>1.0</td>
      <td>28.613895</td>
      <td>77.209006</td>
      <td>Medium</td>
    </tr>
    <tr>
      <th>463</th>
      <td>210.</td>
      <td>--</td>
      <td>Rithala Metro Station</td>
      <td>21.08.2021</td>
      <td>1.0</td>
      <td>28.613895</td>
      <td>77.209006</td>
      <td>Medium</td>
    </tr>
    <tr>
      <th>465</th>
      <td>211.</td>
      <td>SSN Marg</td>
      <td>Y-Point Chattarpur</td>
      <td>21.08.2021</td>
      <td>1.0</td>
      <td>28.463810</td>
      <td>77.186289</td>
      <td>Medium</td>
    </tr>
  </tbody>
</table>
<p>207 rows × 8 columns</p>
</div>




```python
delhi["Drainage"] = 1 / (delhi["Frequency"] + 1)
# Drainage system used which Capicity handle water logging
```


```python
delhi.head()
# New dataset after come Drainage Column.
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
      <th>Sl. No.</th>
      <th>Name of the Road</th>
      <th>Specific location</th>
      <th>Date</th>
      <th>Frequency</th>
      <th>Latitude</th>
      <th>Longitude</th>
      <th>Complaint_Risk</th>
      <th>Drainage</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1.</td>
      <td>Africa Avenue Road</td>
      <td>Both carriageway Madhav Rao Schindia Marg</td>
      <td>01.09.2021</td>
      <td>1.0</td>
      <td>28.434238</td>
      <td>77.300196</td>
      <td>Medium</td>
      <td>0.5</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2.</td>
      <td>Akbar Road</td>
      <td>C-Hexagon, Akbar Road</td>
      <td>28.07.2021</td>
      <td>1.0</td>
      <td>28.602655</td>
      <td>77.208271</td>
      <td>Medium</td>
      <td>0.5</td>
    </tr>
    <tr>
      <th>4</th>
      <td>3.</td>
      <td>Anuvrat Marg</td>
      <td>Lado Sarai towards City Hospital</td>
      <td>13.07.2021</td>
      <td>1.0</td>
      <td>28.516210</td>
      <td>77.188212</td>
      <td>Medium</td>
      <td>0.5</td>
    </tr>
    <tr>
      <th>6</th>
      <td>4.</td>
      <td>Anuvrat Marg</td>
      <td>Near 100 Foota Road</td>
      <td>01.09.2021</td>
      <td>1.0</td>
      <td>28.516210</td>
      <td>77.188212</td>
      <td>Medium</td>
      <td>0.5</td>
    </tr>
    <tr>
      <th>8</th>
      <td>5.</td>
      <td>Ashok Vihar Road</td>
      <td>Near Bartan Market towards Ashok Vihar</td>
      <td>11.09.2021</td>
      <td>1.0</td>
      <td>28.684365</td>
      <td>77.166340</td>
      <td>Medium</td>
      <td>0.5</td>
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
    </tr>
    <tr>
      <th>457</th>
      <td>207.</td>
      <td>Jhilmil Industrial Area, Railway Road</td>
      <td>Kasturba Nagar Underpass</td>
      <td>21.08.2021</td>
      <td>1.0</td>
      <td>28.434238</td>
      <td>77.300196</td>
      <td>Medium</td>
      <td>0.5</td>
    </tr>
    <tr>
      <th>459</th>
      <td>208.</td>
      <td>--</td>
      <td>Monkey Bridge Saleemgarh</td>
      <td>21.08.2021</td>
      <td>1.0</td>
      <td>28.613895</td>
      <td>77.209006</td>
      <td>Medium</td>
      <td>0.5</td>
    </tr>
    <tr>
      <th>461</th>
      <td>209.</td>
      <td>--</td>
      <td>Okhla Mandi</td>
      <td>21.08.2021</td>
      <td>1.0</td>
      <td>28.613895</td>
      <td>77.209006</td>
      <td>Medium</td>
      <td>0.5</td>
    </tr>
    <tr>
      <th>463</th>
      <td>210.</td>
      <td>--</td>
      <td>Rithala Metro Station</td>
      <td>21.08.2021</td>
      <td>1.0</td>
      <td>28.613895</td>
      <td>77.209006</td>
      <td>Medium</td>
      <td>0.5</td>
    </tr>
    <tr>
      <th>465</th>
      <td>211.</td>
      <td>SSN Marg</td>
      <td>Y-Point Chattarpur</td>
      <td>21.08.2021</td>
      <td>1.0</td>
      <td>28.463810</td>
      <td>77.186289</td>
      <td>Medium</td>
      <td>0.5</td>
    </tr>
  </tbody>
</table>
<p>207 rows × 9 columns</p>
</div>



# Data visualization


```python
delhi["Complaint_Risk"].value_counts().plot(kind="bar")
plt.title("Complaint Risk Distribution")
plt.xlabel("Risk Level")
plt.ylabel("Number of Locations")
plt.show()


```


    
![png](output_18_0.png)
    



```python
delhi["Drainage"].value_counts().plot(kind="bar")
plt.title("Drainage Distribution")
plt.xlabel("Drainage Level")
plt.ylabel("Number of Locations")
plt.show()
```


    
![png](output_19_0.png)
    



```python
delhi["Frequency"].value_counts().plot(kind="bar")
plt.title("Frequency Distribution")
plt.xlabel("Frequency Level")
plt.ylabel("Number of Locations")
plt.show()
```


    
![png](output_20_0.png)
    



```python
delhi["Name of the Road"].value_counts().head(8).plot(kind="bar")
plt.title("Most Compaints Name of the Road ")
plt.xlabel("Drainage Level")
plt.ylabel("Number of Locations")
plt.show()
```


    
![png](output_21_0.png)
    



```python
plt.figure(figsize=(8,6))
plt.scatter(delhi["Longitude"], delhi["Latitude"], 
            s=delhi["Frequency"]*20, alpha=0.6)

plt.xlabel("Longitude")
plt.ylabel("Latitude")
plt.title("Waterlogging Complaint Hotspots (Size = Frequency)")
plt.show()

```


    
![png](output_22_0.png)
    



```python
pip install folium
```

    Requirement already satisfied: folium in c:\users\lenovo\anaconda3\lib\site-packages (0.20.0)Note: you may need to restart the kernel to use updated packages.
    
    Requirement already satisfied: branca>=0.6.0 in c:\users\lenovo\anaconda3\lib\site-packages (from folium) (0.8.2)
    Requirement already satisfied: jinja2>=2.9 in c:\users\lenovo\anaconda3\lib\site-packages (from folium) (3.1.4)
    Requirement already satisfied: numpy in c:\users\lenovo\anaconda3\lib\site-packages (from folium) (1.26.4)
    Requirement already satisfied: requests in c:\users\lenovo\anaconda3\lib\site-packages (from folium) (2.32.2)
    Requirement already satisfied: xyzservices in c:\users\lenovo\anaconda3\lib\site-packages (from folium) (2022.9.0)
    Requirement already satisfied: MarkupSafe>=2.0 in c:\users\lenovo\anaconda3\lib\site-packages (from jinja2>=2.9->folium) (2.1.3)
    Requirement already satisfied: charset-normalizer<4,>=2 in c:\users\lenovo\anaconda3\lib\site-packages (from requests->folium) (2.0.4)
    Requirement already satisfied: idna<4,>=2.5 in c:\users\lenovo\anaconda3\lib\site-packages (from requests->folium) (3.7)
    Requirement already satisfied: urllib3<3,>=1.21.1 in c:\users\lenovo\anaconda3\lib\site-packages (from requests->folium) (2.2.2)
    Requirement already satisfied: certifi>=2017.4.17 in c:\users\lenovo\anaconda3\lib\site-packages (from requests->folium) (2024.6.2)
    


```python
import folium

m = folium.Map(location=[28.61, 77.23], zoom_start=11)

for _, row in delhi.iterrows():
    folium.CircleMarker(
        location=[row["Latitude"], row["Longitude"]],
        radius=6,
        popup=f"""
        Road: {row['Name of the Road']}<br>
        Risk: {row['Complaint_Risk']}""",
        color="red" if row["Complaint_Risk"]=="High" else "orange",
        fill=True
    ).add_to(m)

m

```




<div style="width:100%;"><div style="position:relative;width:100%;height:0;padding-bottom:60%;"><span style="color:#565656">Make this Notebook Trusted to load map: File -> Trust Notebook</span><iframe srcdoc="&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;

    &lt;meta http-equiv=&quot;content-type&quot; content=&quot;text/html; charset=UTF-8&quot; /&gt;
    &lt;script src=&quot;https://cdn.jsdelivr.net/npm/leaflet@1.9.3/dist/leaflet.js&quot;&gt;&lt;/script&gt;
    &lt;script src=&quot;https://code.jquery.com/jquery-3.7.1.min.js&quot;&gt;&lt;/script&gt;
    &lt;script src=&quot;https://cdn.jsdelivr.net/npm/bootstrap@5.2.2/dist/js/bootstrap.bundle.min.js&quot;&gt;&lt;/script&gt;
    &lt;script src=&quot;https://cdnjs.cloudflare.com/ajax/libs/Leaflet.awesome-markers/2.0.2/leaflet.awesome-markers.js&quot;&gt;&lt;/script&gt;
    &lt;link rel=&quot;stylesheet&quot; href=&quot;https://cdn.jsdelivr.net/npm/leaflet@1.9.3/dist/leaflet.css&quot;/&gt;
    &lt;link rel=&quot;stylesheet&quot; href=&quot;https://cdn.jsdelivr.net/npm/bootstrap@5.2.2/dist/css/bootstrap.min.css&quot;/&gt;
    &lt;link rel=&quot;stylesheet&quot; href=&quot;https://netdna.bootstrapcdn.com/bootstrap/3.0.0/css/bootstrap-glyphicons.css&quot;/&gt;
    &lt;link rel=&quot;stylesheet&quot; href=&quot;https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.2.0/css/all.min.css&quot;/&gt;
    &lt;link rel=&quot;stylesheet&quot; href=&quot;https://cdnjs.cloudflare.com/ajax/libs/Leaflet.awesome-markers/2.0.2/leaflet.awesome-markers.css&quot;/&gt;
    &lt;link rel=&quot;stylesheet&quot; href=&quot;https://cdn.jsdelivr.net/gh/python-visualization/folium/folium/templates/leaflet.awesome.rotate.min.css&quot;/&gt;

            &lt;meta name=&quot;viewport&quot; content=&quot;width=device-width,
                initial-scale=1.0, maximum-scale=1.0, user-scalable=no&quot; /&gt;
            &lt;style&gt;
                #map_85b6dae56b65c032c36f2ae47006acab {
                    position: relative;
                    width: 100.0%;
                    height: 100.0%;
                    left: 0.0%;
                    top: 0.0%;
                }
                .leaflet-container { font-size: 1rem; }
            &lt;/style&gt;

            &lt;style&gt;html, body {
                width: 100%;
                height: 100%;
                margin: 0;
                padding: 0;
            }
            &lt;/style&gt;

            &lt;style&gt;#map {
                position:absolute;
                top:0;
                bottom:0;
                right:0;
                left:0;
                }
            &lt;/style&gt;

            &lt;script&gt;
                L_NO_TOUCH = false;
                L_DISABLE_3D = false;
            &lt;/script&gt;


&lt;/head&gt;
&lt;body&gt;


            &lt;div class=&quot;folium-map&quot; id=&quot;map_85b6dae56b65c032c36f2ae47006acab&quot; &gt;&lt;/div&gt;

&lt;/body&gt;
&lt;script&gt;


            var map_85b6dae56b65c032c36f2ae47006acab = L.map(
                &quot;map_85b6dae56b65c032c36f2ae47006acab&quot;,
                {
                    center: [28.61, 77.23],
                    crs: L.CRS.EPSG3857,
                    ...{
  &quot;zoom&quot;: 11,
  &quot;zoomControl&quot;: true,
  &quot;preferCanvas&quot;: false,
}

                }
            );





            var tile_layer_546b4cbfa5b563bc6790418c866bc769 = L.tileLayer(
                &quot;https://tile.openstreetmap.org/{z}/{x}/{y}.png&quot;,
                {
  &quot;minZoom&quot;: 0,
  &quot;maxZoom&quot;: 19,
  &quot;maxNativeZoom&quot;: 19,
  &quot;noWrap&quot;: false,
  &quot;attribution&quot;: &quot;\u0026copy; \u003ca href=\&quot;https://www.openstreetmap.org/copyright\&quot;\u003eOpenStreetMap\u003c/a\u003e contributors&quot;,
  &quot;subdomains&quot;: &quot;abc&quot;,
  &quot;detectRetina&quot;: false,
  &quot;tms&quot;: false,
  &quot;opacity&quot;: 1,
}

            );


            tile_layer_546b4cbfa5b563bc6790418c866bc769.addTo(map_85b6dae56b65c032c36f2ae47006acab);


            var circle_marker_44341308cd1ccd5bf41dab99f6c6877e = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_720ca7f940c6dd0732457036747cc76f = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_249c630855f6ac53249920c5d9cfcaf1 = $(`&lt;div id=&quot;html_249c630855f6ac53249920c5d9cfcaf1&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Africa Avenue Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_720ca7f940c6dd0732457036747cc76f.setContent(html_249c630855f6ac53249920c5d9cfcaf1);



        circle_marker_44341308cd1ccd5bf41dab99f6c6877e.bindPopup(popup_720ca7f940c6dd0732457036747cc76f)
        ;




            var circle_marker_6520b5991a012ed6005c7791066524f6 = L.circleMarker(
                [28.6107539, 77.2263128],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_afc5039770a68f971d0f1b250f23120c = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_8b0f31f952a58b7f743342949dfe4a48 = $(`&lt;div id=&quot;html_8b0f31f952a58b7f743342949dfe4a48&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Akbar Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_afc5039770a68f971d0f1b250f23120c.setContent(html_8b0f31f952a58b7f743342949dfe4a48);



        circle_marker_6520b5991a012ed6005c7791066524f6.bindPopup(popup_afc5039770a68f971d0f1b250f23120c)
        ;




            var circle_marker_bab6e7946b4050835e90d81ec3198ab7 = L.circleMarker(
                [28.5275279, 77.1893998],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_697f076100f9d9d7582dfed70bcd2285 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_0f28cf8b20b1c9d611682fe0296ad07c = $(`&lt;div id=&quot;html_0f28cf8b20b1c9d611682fe0296ad07c&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Anuvrat Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_697f076100f9d9d7582dfed70bcd2285.setContent(html_0f28cf8b20b1c9d611682fe0296ad07c);



        circle_marker_bab6e7946b4050835e90d81ec3198ab7.bindPopup(popup_697f076100f9d9d7582dfed70bcd2285)
        ;




            var circle_marker_66eab0d30e8e73e63ff02aea091d842e = L.circleMarker(
                [28.5275279, 77.1893998],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_7c377bcf6b8cddb58f75d3fc8536e149 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_0e4be4ebd5a0622ffbc4707dba358525 = $(`&lt;div id=&quot;html_0e4be4ebd5a0622ffbc4707dba358525&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Anuvrat Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_7c377bcf6b8cddb58f75d3fc8536e149.setContent(html_0e4be4ebd5a0622ffbc4707dba358525);



        circle_marker_66eab0d30e8e73e63ff02aea091d842e.bindPopup(popup_7c377bcf6b8cddb58f75d3fc8536e149)
        ;




            var circle_marker_4afd3ef0ea81074a57e3e31c8caaa1ec = L.circleMarker(
                [28.6843649, 77.16634],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_ede092df4e97977b223bc266e2742d77 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_8179f4b34b7ad52f9d63eda9878444ef = $(`&lt;div id=&quot;html_8179f4b34b7ad52f9d63eda9878444ef&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ashok Vihar Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_ede092df4e97977b223bc266e2742d77.setContent(html_8179f4b34b7ad52f9d63eda9878444ef);



        circle_marker_4afd3ef0ea81074a57e3e31c8caaa1ec.bindPopup(popup_ede092df4e97977b223bc266e2742d77)
        ;




            var circle_marker_66e351afa5b7b61b9aee86f8c775c4c5 = L.circleMarker(
                [28.6251246, 77.2097432],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_cd4a589eb6bf540775db7b2bd936ebad = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_47b01d540ee87f9705b7d515a17d2cea = $(`&lt;div id=&quot;html_47b01d540ee87f9705b7d515a17d2cea&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ashoka Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_cd4a589eb6bf540775db7b2bd936ebad.setContent(html_47b01d540ee87f9705b7d515a17d2cea);



        circle_marker_66e351afa5b7b61b9aee86f8c775c4c5.bindPopup(popup_cd4a589eb6bf540775db7b2bd936ebad)
        ;




            var circle_marker_f2905d0affc901d05fb424c6f8676b8d = L.circleMarker(
                [28.6251246, 77.2097432],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_67a0d58479a61721687489cf431f9796 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_10cdbddd6d44787d60bdd07826f72845 = $(`&lt;div id=&quot;html_10cdbddd6d44787d60bdd07826f72845&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ashoka Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_67a0d58479a61721687489cf431f9796.setContent(html_10cdbddd6d44787d60bdd07826f72845);



        circle_marker_f2905d0affc901d05fb424c6f8676b8d.bindPopup(popup_67a0d58479a61721687489cf431f9796)
        ;




            var circle_marker_a3890d8a3cbbb3b3375efd1b23da1442 = L.circleMarker(
                [28.6251246, 77.2097432],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_e8585ccb0282161107dc70f4f74ab634 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_e39880ab8db41a359101ecdc732fa65b = $(`&lt;div id=&quot;html_e39880ab8db41a359101ecdc732fa65b&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ashoka Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_e8585ccb0282161107dc70f4f74ab634.setContent(html_e39880ab8db41a359101ecdc732fa65b);



        circle_marker_a3890d8a3cbbb3b3375efd1b23da1442.bindPopup(popup_e8585ccb0282161107dc70f4f74ab634)
        ;




            var circle_marker_a61f0933ba1937b67181218f3e7161f3 = L.circleMarker(
                [28.6120711, 77.0325062],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_982805883bf2478dc490317f3a8452c5 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_8a7d6874954c072ee02189dec9ab024b = $(`&lt;div id=&quot;html_8a7d6874954c072ee02189dec9ab024b&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Astha Kunj Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_982805883bf2478dc490317f3a8452c5.setContent(html_8a7d6874954c072ee02189dec9ab024b);



        circle_marker_a61f0933ba1937b67181218f3e7161f3.bindPopup(popup_982805883bf2478dc490317f3a8452c5)
        ;




            var circle_marker_ff66c58e4b130a4b57447ec213211707 = L.circleMarker(
                [28.5805029, 77.211666],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_3959573d242f92628975403ead2c6180 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_7e6dfd275d4d815f2bf38d41e9cf46d0 = $(`&lt;div id=&quot;html_7e6dfd275d4d815f2bf38d41e9cf46d0&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Aurobindo Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_3959573d242f92628975403ead2c6180.setContent(html_7e6dfd275d4d815f2bf38d41e9cf46d0);



        circle_marker_ff66c58e4b130a4b57447ec213211707.bindPopup(popup_3959573d242f92628975403ead2c6180)
        ;




            var circle_marker_509223f65f89fc85c1e90c90a749cb1f = L.circleMarker(
                [28.5805029, 77.211666],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_6249c43e7d69bd34404e9663063577f0 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_3b54ad7bd1c8370854e187d4d4f354fa = $(`&lt;div id=&quot;html_3b54ad7bd1c8370854e187d4d4f354fa&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Aurobindo Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_6249c43e7d69bd34404e9663063577f0.setContent(html_3b54ad7bd1c8370854e187d4d4f354fa);



        circle_marker_509223f65f89fc85c1e90c90a749cb1f.bindPopup(popup_6249c43e7d69bd34404e9663063577f0)
        ;




            var circle_marker_f7745abb990954ef0f067b4bf5009121 = L.circleMarker(
                [28.5805029, 77.211666],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_0a1e53e12985c6073b10bd9c7dd6b447 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_904d7f8228331894c7bdc076c034ca71 = $(`&lt;div id=&quot;html_904d7f8228331894c7bdc076c034ca71&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Aurobindo Marg&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_0a1e53e12985c6073b10bd9c7dd6b447.setContent(html_904d7f8228331894c7bdc076c034ca71);



        circle_marker_f7745abb990954ef0f067b4bf5009121.bindPopup(popup_0a1e53e12985c6073b10bd9c7dd6b447)
        ;




            var circle_marker_2b1ecff7c93d135afcb6725f988295dc = L.circleMarker(
                [28.5805029, 77.211666],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_9db14dc8dea079a8463b095934745de0 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_d49e590b6e307eac5feca3ac31f02ee0 = $(`&lt;div id=&quot;html_d49e590b6e307eac5feca3ac31f02ee0&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Aurobindo Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_9db14dc8dea079a8463b095934745de0.setContent(html_d49e590b6e307eac5feca3ac31f02ee0);



        circle_marker_2b1ecff7c93d135afcb6725f988295dc.bindPopup(popup_9db14dc8dea079a8463b095934745de0)
        ;




            var circle_marker_8270d476b97be3cc52474d2517b8c8bb = L.circleMarker(
                [28.5913801, 77.2128294],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_ac7b3933affcc2c9add6af14b9ff7cbe = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_30f89b63ee57131cbe2c6869697bb241 = $(`&lt;div id=&quot;html_30f89b63ee57131cbe2c6869697bb241&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Aurobindo Marg&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_ac7b3933affcc2c9add6af14b9ff7cbe.setContent(html_30f89b63ee57131cbe2c6869697bb241);



        circle_marker_8270d476b97be3cc52474d2517b8c8bb.bindPopup(popup_ac7b3933affcc2c9add6af14b9ff7cbe)
        ;




            var circle_marker_8716883e322baf641e0f1e0fe50359b5 = L.circleMarker(
                [28.5913801, 77.2128294],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_203032bdfd5883607fb245cb8b9a26c3 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_6e6ba87ae55b7f779100d3befb0eea37 = $(`&lt;div id=&quot;html_6e6ba87ae55b7f779100d3befb0eea37&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Aurobindo Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_203032bdfd5883607fb245cb8b9a26c3.setContent(html_6e6ba87ae55b7f779100d3befb0eea37);



        circle_marker_8716883e322baf641e0f1e0fe50359b5.bindPopup(popup_203032bdfd5883607fb245cb8b9a26c3)
        ;




            var circle_marker_569f097e78ca8d988845b2c464cd0830 = L.circleMarker(
                [28.5913801, 77.2128294],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_6ba93ce743970e58ab9a0043f4d73e00 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_2710eab285eba47116adebdab9251c40 = $(`&lt;div id=&quot;html_2710eab285eba47116adebdab9251c40&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Aurobindo Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_6ba93ce743970e58ab9a0043f4d73e00.setContent(html_2710eab285eba47116adebdab9251c40);



        circle_marker_569f097e78ca8d988845b2c464cd0830.bindPopup(popup_6ba93ce743970e58ab9a0043f4d73e00)
        ;




            var circle_marker_c3ac63f0cdf082eed4dd67f9989e1c37 = L.circleMarker(
                [28.5805029, 77.211666],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_4143d5bea1356c6994f47d96c18c22e3 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_a74e3e7783a0a24da76f9e04a8af965b = $(`&lt;div id=&quot;html_a74e3e7783a0a24da76f9e04a8af965b&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Aurobindo Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_4143d5bea1356c6994f47d96c18c22e3.setContent(html_a74e3e7783a0a24da76f9e04a8af965b);



        circle_marker_c3ac63f0cdf082eed4dd67f9989e1c37.bindPopup(popup_4143d5bea1356c6994f47d96c18c22e3)
        ;




            var circle_marker_194312107a34c93388d67a253698a5b0 = L.circleMarker(
                [28.7048332, 77.2115558],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_18459d3c3c0244aed3b76b25e9c6437c = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_d93a0dc43e35d055070de56890a8bd28 = $(`&lt;div id=&quot;html_d93a0dc43e35d055070de56890a8bd28&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Banda Bahadur Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_18459d3c3c0244aed3b76b25e9c6437c.setContent(html_d93a0dc43e35d055070de56890a8bd28);



        circle_marker_194312107a34c93388d67a253698a5b0.bindPopup(popup_18459d3c3c0244aed3b76b25e9c6437c)
        ;




            var circle_marker_37f26d21a86e53a4f245193cc0ce5866 = L.circleMarker(
                [28.7765755, 77.0461752],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_6b8848e67b49bba6080d118e901cd317 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_75d8ab981cd6423ad686aa11f1cfaf58 = $(`&lt;div id=&quot;html_75d8ab981cd6423ad686aa11f1cfaf58&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Bawana Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_6b8848e67b49bba6080d118e901cd317.setContent(html_75d8ab981cd6423ad686aa11f1cfaf58);



        circle_marker_37f26d21a86e53a4f245193cc0ce5866.bindPopup(popup_6b8848e67b49bba6080d118e901cd317)
        ;




            var circle_marker_59ee956f5b15fbc5a5c3dc990f0a58e1 = L.circleMarker(
                [28.6119146, 77.2468372],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_3d840742fc2c99488c421dc00979d344 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_b555d8263f4af52263e3e6db9d953c8d = $(`&lt;div id=&quot;html_b555d8263f4af52263e3e6db9d953c8d&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Bhairon Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_3d840742fc2c99488c421dc00979d344.setContent(html_b555d8263f4af52263e3e6db9d953c8d);



        circle_marker_59ee956f5b15fbc5a5c3dc990f0a58e1.bindPopup(popup_3d840742fc2c99488c421dc00979d344)
        ;




            var circle_marker_6bc3e8832f7a249c69da4494446c692e = L.circleMarker(
                [28.6677844, 77.2126945],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_9f1a1d5d9704ff14654468c6457e0004 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_ae915656b2382e5fbb4ef087a1bb7494 = $(`&lt;div id=&quot;html_ae915656b2382e5fbb4ef087a1bb7494&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Boulevard Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_9f1a1d5d9704ff14654468c6457e0004.setContent(html_ae915656b2382e5fbb4ef087a1bb7494);



        circle_marker_6bc3e8832f7a249c69da4494446c692e.bindPopup(popup_9f1a1d5d9704ff14654468c6457e0004)
        ;




            var circle_marker_35d7f06dab42f73de6af10524b86e90a = L.circleMarker(
                [28.6677844, 77.2126945],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_7fb739856c85cbec16a0654a6c97186c = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_2edbc52b0a3d78cf57fa4c36c99e1d7e = $(`&lt;div id=&quot;html_2edbc52b0a3d78cf57fa4c36c99e1d7e&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Boulevard Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_7fb739856c85cbec16a0654a6c97186c.setContent(html_2edbc52b0a3d78cf57fa4c36c99e1d7e);



        circle_marker_35d7f06dab42f73de6af10524b86e90a.bindPopup(popup_7fb739856c85cbec16a0654a6c97186c)
        ;




            var circle_marker_1484a0f95d1a8e540d5f2d124aaac0ea = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_e0dfdecab8dd51019029f468c1b32e7f = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_03e88a46eb3b56c4d00846a9d49efe7b = $(`&lt;div id=&quot;html_03e88a46eb3b56c4d00846a9d49efe7b&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: BSZ Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_e0dfdecab8dd51019029f468c1b32e7f.setContent(html_03e88a46eb3b56c4d00846a9d49efe7b);



        circle_marker_1484a0f95d1a8e540d5f2d124aaac0ea.bindPopup(popup_e0dfdecab8dd51019029f468c1b32e7f)
        ;




            var circle_marker_9f6a67ce68114649405415339743957e = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_36db681ba5bc77b9c1ed90823304385d = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_5b4035b55a6abb0861ca9815f35cfac8 = $(`&lt;div id=&quot;html_5b4035b55a6abb0861ca9815f35cfac8&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Choudhary Fateh Singh Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_36db681ba5bc77b9c1ed90823304385d.setContent(html_5b4035b55a6abb0861ca9815f35cfac8);



        circle_marker_9f6a67ce68114649405415339743957e.bindPopup(popup_36db681ba5bc77b9c1ed90823304385d)
        ;




            var circle_marker_35415fc5e506d157457abc0e571e2d0d = L.circleMarker(
                [28.6149602, 77.0834121],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_b0f8837e3901b3e4eb4cc5025ba27ab9 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_b3c16d382f7dd4b08c5c9638e6c5edd7 = $(`&lt;div id=&quot;html_b3c16d382f7dd4b08c5c9638e6c5edd7&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Dabri Flyover&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_b0f8837e3901b3e4eb4cc5025ba27ab9.setContent(html_b3c16d382f7dd4b08c5c9638e6c5edd7);



        circle_marker_35415fc5e506d157457abc0e571e2d0d.bindPopup(popup_b0f8837e3901b3e4eb4cc5025ba27ab9)
        ;




            var circle_marker_de7c55f2a5e5b973e20a08b546c7e98b = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_a75e18e0059f7f27f4bee46593e83ed5 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_77216f281b3320eeda339bfc6f64241f = $(`&lt;div id=&quot;html_77216f281b3320eeda339bfc6f64241f&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: DDU Marg (Deen Dayal Upadhyay Marg)&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_a75e18e0059f7f27f4bee46593e83ed5.setContent(html_77216f281b3320eeda339bfc6f64241f);



        circle_marker_de7c55f2a5e5b973e20a08b546c7e98b.bindPopup(popup_a75e18e0059f7f27f4bee46593e83ed5)
        ;




            var circle_marker_5f3e55ee2a290de6b26189b82500a299 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_26870f8493fa4b93a568a1559dda52e8 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_7657f75a38b53016c549309772ef8457 = $(`&lt;div id=&quot;html_7657f75a38b53016c549309772ef8457&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Dr. Bhim Rao Ambedkar Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_26870f8493fa4b93a568a1559dda52e8.setContent(html_7657f75a38b53016c549309772ef8457);



        circle_marker_5f3e55ee2a290de6b26189b82500a299.bindPopup(popup_26870f8493fa4b93a568a1559dda52e8)
        ;




            var circle_marker_9743ef63a1f838794e112f6b838fcde4 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_8540e21e2705434eac5ea090322df57b = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_c7811c3cbd90754d8a3a83fdca610674 = $(`&lt;div id=&quot;html_c7811c3cbd90754d8a3a83fdca610674&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Drain Road (Dabri-Dwarka)&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_8540e21e2705434eac5ea090322df57b.setContent(html_c7811c3cbd90754d8a3a83fdca610674);



        circle_marker_9743ef63a1f838794e112f6b838fcde4.bindPopup(popup_8540e21e2705434eac5ea090322df57b)
        ;




            var circle_marker_3fcbba7cbfe47d02751e953c9dd29b17 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_39b940ef90a3d53f4099d9a9594650e5 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_3577eff5779522cc7edd189e98d8cdfd = $(`&lt;div id=&quot;html_3577eff5779522cc7edd189e98d8cdfd&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Dwarka Link Road&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_39b940ef90a3d53f4099d9a9594650e5.setContent(html_3577eff5779522cc7edd189e98d8cdfd);



        circle_marker_3fcbba7cbfe47d02751e953c9dd29b17.bindPopup(popup_39b940ef90a3d53f4099d9a9594650e5)
        ;




            var circle_marker_42f6de0daf90029ccce85f3fba7ec773 = L.circleMarker(
                [28.5954011, 77.0738061],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_e71107ab531a0ea16e4b8c07435d0f53 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_cb049f7b7c270b9876b22908a9dd97a9 = $(`&lt;div id=&quot;html_cb049f7b7c270b9876b22908a9dd97a9&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Dwarka Road&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_e71107ab531a0ea16e4b8c07435d0f53.setContent(html_cb049f7b7c270b9876b22908a9dd97a9);



        circle_marker_42f6de0daf90029ccce85f3fba7ec773.bindPopup(popup_e71107ab531a0ea16e4b8c07435d0f53)
        ;




            var circle_marker_8c22eecf41568c2b93f9bad9b490d99d = L.circleMarker(
                [28.5954011, 77.0738061],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_1e7853a3122c7be13fc38a479cb86950 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_daef5728f09cc9a3ebbffddb9c79f2fc = $(`&lt;div id=&quot;html_daef5728f09cc9a3ebbffddb9c79f2fc&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Dwarka Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_1e7853a3122c7be13fc38a479cb86950.setContent(html_daef5728f09cc9a3ebbffddb9c79f2fc);



        circle_marker_8c22eecf41568c2b93f9bad9b490d99d.bindPopup(popup_1e7853a3122c7be13fc38a479cb86950)
        ;




            var circle_marker_00e765a18b7e17bcd3e6bc83d42a9199 = L.circleMarker(
                [28.5954011, 77.0738061],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_005eed6c0a2bf896570a1e446b031000 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_137f063c8e98731d938ea3dde36272da = $(`&lt;div id=&quot;html_137f063c8e98731d938ea3dde36272da&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Dwarka Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_005eed6c0a2bf896570a1e446b031000.setContent(html_137f063c8e98731d938ea3dde36272da);



        circle_marker_00e765a18b7e17bcd3e6bc83d42a9199.bindPopup(popup_005eed6c0a2bf896570a1e446b031000)
        ;




            var circle_marker_06eeeec88005ad848407fde76d0e42bc = L.circleMarker(
                [28.5954011, 77.0738061],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_c5b38f64e10bcbea2f9793cd43fc315a = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_b4da5ac0c97a24a9b22518485002c1ea = $(`&lt;div id=&quot;html_b4da5ac0c97a24a9b22518485002c1ea&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Dwarka Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_c5b38f64e10bcbea2f9793cd43fc315a.setContent(html_b4da5ac0c97a24a9b22518485002c1ea);



        circle_marker_06eeeec88005ad848407fde76d0e42bc.bindPopup(popup_c5b38f64e10bcbea2f9793cd43fc315a)
        ;




            var circle_marker_30fa36b1d1eff174e067d869062d2194 = L.circleMarker(
                [28.6387617, 77.1431242],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_0b38fa4f43cf912d20e4393a6f9570ed = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_9fb18c4183d92c4328eed07aa6ab9c3a = $(`&lt;div id=&quot;html_9fb18c4183d92c4328eed07aa6ab9c3a&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Girdhari Lal Goswami Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_0b38fa4f43cf912d20e4393a6f9570ed.setContent(html_9fb18c4183d92c4328eed07aa6ab9c3a);



        circle_marker_30fa36b1d1eff174e067d869062d2194.bindPopup(popup_0b38fa4f43cf912d20e4393a6f9570ed)
        ;




            var circle_marker_dcb52f96fca686d4bcacdba5563ba7c8 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_9b16dcf411dc6c7f5c039a3c2e0f837f = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_d956749e38657bca4a2de6e29d5d9d9f = $(`&lt;div id=&quot;html_d956749e38657bca4a2de6e29d5d9d9f&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: GT Road / Old GT Road&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_9b16dcf411dc6c7f5c039a3c2e0f837f.setContent(html_d956749e38657bca4a2de6e29d5d9d9f);



        circle_marker_dcb52f96fca686d4bcacdba5563ba7c8.bindPopup(popup_9b16dcf411dc6c7f5c039a3c2e0f837f)
        ;




            var circle_marker_a3f5956be8602a13fbe756e80a8adfc9 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_6ef590b69c99f0a737c5e361828e9267 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_ea3ccf07dcabc08407d5af4dfc0bf910 = $(`&lt;div id=&quot;html_ea3ccf07dcabc08407d5af4dfc0bf910&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: GT Road / Old GT Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_6ef590b69c99f0a737c5e361828e9267.setContent(html_ea3ccf07dcabc08407d5af4dfc0bf910);



        circle_marker_a3f5956be8602a13fbe756e80a8adfc9.bindPopup(popup_6ef590b69c99f0a737c5e361828e9267)
        ;




            var circle_marker_46920beea01f734eeb8f278261796255 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_84b73d7787aa792cde729c1286d13584 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_13d84be6648b3317dca9a20077893284 = $(`&lt;div id=&quot;html_13d84be6648b3317dca9a20077893284&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: GT Road / Old GT Road&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_84b73d7787aa792cde729c1286d13584.setContent(html_13d84be6648b3317dca9a20077893284);



        circle_marker_46920beea01f734eeb8f278261796255.bindPopup(popup_84b73d7787aa792cde729c1286d13584)
        ;




            var circle_marker_5799f22da22b12a22f4580e3530fdf69 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_79b67578b61f009d3f65deb3dcb3f75c = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_a8a65cef0d5761eec57b9e73e477239d = $(`&lt;div id=&quot;html_a8a65cef0d5761eec57b9e73e477239d&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: GT Road / Old GT Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_79b67578b61f009d3f65deb3dcb3f75c.setContent(html_a8a65cef0d5761eec57b9e73e477239d);



        circle_marker_5799f22da22b12a22f4580e3530fdf69.bindPopup(popup_79b67578b61f009d3f65deb3dcb3f75c)
        ;




            var circle_marker_42e817c9be3ccceda2fa1c4674827391 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_12e6c9980103dad72f57957553f9d8e0 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_33b2cfd779d3af732467a88cba8b5443 = $(`&lt;div id=&quot;html_33b2cfd779d3af732467a88cba8b5443&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: GT Road / Old GT Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_12e6c9980103dad72f57957553f9d8e0.setContent(html_33b2cfd779d3af732467a88cba8b5443);



        circle_marker_42e817c9be3ccceda2fa1c4674827391.bindPopup(popup_12e6c9980103dad72f57957553f9d8e0)
        ;




            var circle_marker_8663c38ea932f6b91f42d1155f28fb9c = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_7d6174ea5d47d96c79dc2145b4f01537 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_f7995a41371a43f4b33ea4679ebda119 = $(`&lt;div id=&quot;html_f7995a41371a43f4b33ea4679ebda119&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: GT Road / Old GT Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_7d6174ea5d47d96c79dc2145b4f01537.setContent(html_f7995a41371a43f4b33ea4679ebda119);



        circle_marker_8663c38ea932f6b91f42d1155f28fb9c.bindPopup(popup_7d6174ea5d47d96c79dc2145b4f01537)
        ;




            var circle_marker_a58aad4339f3ef98e79eba44f7ac4f1c = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_820b25f8d3b05c8a0cf57093a9eb7f20 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_0ae06156b02eb9b0f21e88002513220c = $(`&lt;div id=&quot;html_0ae06156b02eb9b0f21e88002513220c&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: GTK Road&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_820b25f8d3b05c8a0cf57093a9eb7f20.setContent(html_0ae06156b02eb9b0f21e88002513220c);



        circle_marker_a58aad4339f3ef98e79eba44f7ac4f1c.bindPopup(popup_820b25f8d3b05c8a0cf57093a9eb7f20)
        ;




            var circle_marker_0fee25f516d9dab6e81bb84900321c8b = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_56155916b85bfc71aa55dbf1575b5cc9 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_2048246004e5fd6f1b35177291facfa4 = $(`&lt;div id=&quot;html_2048246004e5fd6f1b35177291facfa4&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: GTK Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_56155916b85bfc71aa55dbf1575b5cc9.setContent(html_2048246004e5fd6f1b35177291facfa4);



        circle_marker_0fee25f516d9dab6e81bb84900321c8b.bindPopup(popup_56155916b85bfc71aa55dbf1575b5cc9)
        ;




            var circle_marker_dd23a7ad1003e139c0eddfb268674373 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_d21ddd9dc6be0c9b41269c12966093eb = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_0d7011e72a9caa21c7f69d242fb4abb8 = $(`&lt;div id=&quot;html_0d7011e72a9caa21c7f69d242fb4abb8&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: GTK Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_d21ddd9dc6be0c9b41269c12966093eb.setContent(html_0d7011e72a9caa21c7f69d242fb4abb8);



        circle_marker_dd23a7ad1003e139c0eddfb268674373.bindPopup(popup_d21ddd9dc6be0c9b41269c12966093eb)
        ;




            var circle_marker_d43b2668048e1636477753cbb7607f8a = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_7eddf30020145545f1021d0cd24a7afb = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_be296b887549c1943f6c63c9fbc118c1 = $(`&lt;div id=&quot;html_be296b887549c1943f6c63c9fbc118c1&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: GTK Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_7eddf30020145545f1021d0cd24a7afb.setContent(html_be296b887549c1943f6c63c9fbc118c1);



        circle_marker_d43b2668048e1636477753cbb7607f8a.bindPopup(popup_7eddf30020145545f1021d0cd24a7afb)
        ;




            var circle_marker_53c7c2b649e67d9ff062619ca9bbea54 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_2e6c3d9cd2a7acf64ec8cc903c5f2029 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_8ecc844a7af2ade7dbc7c3a855e4f739 = $(`&lt;div id=&quot;html_8ecc844a7af2ade7dbc7c3a855e4f739&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: GTK Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_2e6c3d9cd2a7acf64ec8cc903c5f2029.setContent(html_8ecc844a7af2ade7dbc7c3a855e4f739);



        circle_marker_53c7c2b649e67d9ff062619ca9bbea54.bindPopup(popup_2e6c3d9cd2a7acf64ec8cc903c5f2029)
        ;




            var circle_marker_d326a8f7078d2f7db997d63280dd5a1f = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_285df9dd8ab36076aaf4472b19455a12 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_03d76a78a000fe66c38d609358b9d04a = $(`&lt;div id=&quot;html_03d76a78a000fe66c38d609358b9d04a&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: GTK Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_285df9dd8ab36076aaf4472b19455a12.setContent(html_03d76a78a000fe66c38d609358b9d04a);



        circle_marker_d326a8f7078d2f7db997d63280dd5a1f.bindPopup(popup_285df9dd8ab36076aaf4472b19455a12)
        ;




            var circle_marker_e57c830719749ea5d1e4a2f1e82db9c8 = L.circleMarker(
                [28.6671335, 77.2166137],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_5f96aced272169a4079c97bb7ad4201f = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_e60c1b82e168095561c39b0e7de214ee = $(`&lt;div id=&quot;html_e60c1b82e168095561c39b0e7de214ee&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Hardev Sahai Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_5f96aced272169a4079c97bb7ad4201f.setContent(html_e60c1b82e168095561c39b0e7de214ee);



        circle_marker_e57c830719749ea5d1e4a2f1e82db9c8.bindPopup(popup_5f96aced272169a4079c97bb7ad4201f)
        ;




            var circle_marker_08487258d8b291ca64224559d47b4bf7 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_9571f258595dbd0c4e93f4767a8f081c = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_40164e11c503e3395e0ee4d281fce234 = $(`&lt;div id=&quot;html_40164e11c503e3395e0ee4d281fce234&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Inder Chandra Shastri Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_9571f258595dbd0c4e93f4767a8f081c.setContent(html_40164e11c503e3395e0ee4d281fce234);



        circle_marker_08487258d8b291ca64224559d47b4bf7.bindPopup(popup_9571f258595dbd0c4e93f4767a8f081c)
        ;




            var circle_marker_e71f8570178288ca2de10f4e8580a046 = L.circleMarker(
                [28.7972131, 77.0304395],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_cc8c42ed6fc7bdac1ae7c0fe1accb3a6 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_73728f183e17ef8de867aca46237200a = $(`&lt;div id=&quot;html_73728f183e17ef8de867aca46237200a&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Kanjhawala – Bawana Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_cc8c42ed6fc7bdac1ae7c0fe1accb3a6.setContent(html_73728f183e17ef8de867aca46237200a);



        circle_marker_e71f8570178288ca2de10f4e8580a046.bindPopup(popup_cc8c42ed6fc7bdac1ae7c0fe1accb3a6)
        ;




            var circle_marker_8debeed6fe3b34a8e3c348c828dc13c6 = L.circleMarker(
                [28.7008243, 77.0925141],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_32814b2fa5da0ae951faf35bab7a8936 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_d07f980d7991f30f61915bd931555be1 = $(`&lt;div id=&quot;html_d07f980d7991f30f61915bd931555be1&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Kanjhawala Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_32814b2fa5da0ae951faf35bab7a8936.setContent(html_d07f980d7991f30f61915bd931555be1);



        circle_marker_8debeed6fe3b34a8e3c348c828dc13c6.bindPopup(popup_32814b2fa5da0ae951faf35bab7a8936)
        ;




            var circle_marker_6e62e1587d8007533196448cf7a76ce1 = L.circleMarker(
                [28.6003404, 77.1967367],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_9110f73ef43eb3f773778bcd74d46413 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_ec50f98eaa401a55a3017db5ee2ad8e1 = $(`&lt;div id=&quot;html_ec50f98eaa401a55a3017db5ee2ad8e1&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Kautilaya Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_9110f73ef43eb3f773778bcd74d46413.setContent(html_ec50f98eaa401a55a3017db5ee2ad8e1);



        circle_marker_6e62e1587d8007533196448cf7a76ce1.bindPopup(popup_9110f73ef43eb3f773778bcd74d46413)
        ;




            var circle_marker_7a63728223eb987772b32dbcc96a1c6f = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_3599352da9eb37bd84ed4aa4e50b477b = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_e5ead00d5ce0179c5adb900a3b74fefc = $(`&lt;div id=&quot;html_e5ead00d5ce0179c5adb900a3b74fefc&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Kemal Attaturk Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_3599352da9eb37bd84ed4aa4e50b477b.setContent(html_e5ead00d5ce0179c5adb900a3b74fefc);



        circle_marker_7a63728223eb987772b32dbcc96a1c6f.bindPopup(popup_3599352da9eb37bd84ed4aa4e50b477b)
        ;




            var circle_marker_13ea7037bb9a01596e3f4496297d7960 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_149d7a11442bd9285069c1f02607e3f9 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_b74f1e191a086f8059501ae73fd3c92a = $(`&lt;div id=&quot;html_b74f1e191a086f8059501ae73fd3c92a&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Khadak Singh Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_149d7a11442bd9285069c1f02607e3f9.setContent(html_b74f1e191a086f8059501ae73fd3c92a);



        circle_marker_13ea7037bb9a01596e3f4496297d7960.bindPopup(popup_149d7a11442bd9285069c1f02607e3f9)
        ;




            var circle_marker_429d5a4d0459134fe95734539a8baf6e = L.circleMarker(
                [28.3382343, 77.3160567],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_7312dde284dba47f9be2afc68f6057c6 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_1f8903412e2238b014bdd89a0da901b0 = $(`&lt;div id=&quot;html_1f8903412e2238b014bdd89a0da901b0&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Khera Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_7312dde284dba47f9be2afc68f6057c6.setContent(html_1f8903412e2238b014bdd89a0da901b0);



        circle_marker_429d5a4d0459134fe95734539a8baf6e.bindPopup(popup_7312dde284dba47f9be2afc68f6057c6)
        ;




            var circle_marker_bcbadd6144b97f652335d8e1aabf9b8f = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_13997e9aef37f06335c81bb352bbeb40 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_c855821bb27d59219cfa51916365dd1e = $(`&lt;div id=&quot;html_c855821bb27d59219cfa51916365dd1e&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Krishna Manan Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_13997e9aef37f06335c81bb352bbeb40.setContent(html_c855821bb27d59219cfa51916365dd1e);



        circle_marker_bcbadd6144b97f652335d8e1aabf9b8f.bindPopup(popup_13997e9aef37f06335c81bb352bbeb40)
        ;




            var circle_marker_f3a534af50da275613a1d91136b43857 = L.circleMarker(
                [28.5529995, 77.2453159],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_4148acca781bcd88926e59d5f33db9a7 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_a27e6abbaf3a0d43ca574c6da52ca0af = $(`&lt;div id=&quot;html_a27e6abbaf3a0d43ca574c6da52ca0af&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Lala Lajpat Rai Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_4148acca781bcd88926e59d5f33db9a7.setContent(html_a27e6abbaf3a0d43ca574c6da52ca0af);



        circle_marker_f3a534af50da275613a1d91136b43857.bindPopup(popup_4148acca781bcd88926e59d5f33db9a7)
        ;




            var circle_marker_9daec0ab3bfc3d34d1429b375ebeabc5 = L.circleMarker(
                [28.5529995, 77.2453159],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_e640954db51851ca51c9e2271e579445 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_24f153ab66071124fbdee3cf495babb5 = $(`&lt;div id=&quot;html_24f153ab66071124fbdee3cf495babb5&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Lala Lajpat Rai Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_e640954db51851ca51c9e2271e579445.setContent(html_24f153ab66071124fbdee3cf495babb5);



        circle_marker_9daec0ab3bfc3d34d1429b375ebeabc5.bindPopup(popup_e640954db51851ca51c9e2271e579445)
        ;




            var circle_marker_1b4a7e7dcddd2564635aaa1fed659181 = L.circleMarker(
                [28.5529995, 77.2453159],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_1fa24ac318420ebe5c31d9e3fa4eb483 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_09f6cd32c4470b5cbdd59e934a41079e = $(`&lt;div id=&quot;html_09f6cd32c4470b5cbdd59e934a41079e&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Lala Lajpat Rai Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_1fa24ac318420ebe5c31d9e3fa4eb483.setContent(html_09f6cd32c4470b5cbdd59e934a41079e);



        circle_marker_1b4a7e7dcddd2564635aaa1fed659181.bindPopup(popup_1fa24ac318420ebe5c31d9e3fa4eb483)
        ;




            var circle_marker_d3f14d9ed9b1677e10b969aadeeb5bb9 = L.circleMarker(
                [28.5529995, 77.2453159],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_2fd9b394135905f7dcd1fcca142d387f = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_4a82eae2fd7357758f4abc13f396f810 = $(`&lt;div id=&quot;html_4a82eae2fd7357758f4abc13f396f810&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Lala Lajpat Rai Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_2fd9b394135905f7dcd1fcca142d387f.setContent(html_4a82eae2fd7357758f4abc13f396f810);



        circle_marker_d3f14d9ed9b1677e10b969aadeeb5bb9.bindPopup(popup_2fd9b394135905f7dcd1fcca142d387f)
        ;




            var circle_marker_a442ecaae4b8ae0baf8b4d2066c0153a = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_a869e16d0f63976b082c3f7ce9d5ce21 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_73d8aaf62f8d6784e7d7357d67e6180a = $(`&lt;div id=&quot;html_73d8aaf62f8d6784e7d7357d67e6180a&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Lampur – Narela Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_a869e16d0f63976b082c3f7ce9d5ce21.setContent(html_73d8aaf62f8d6784e7d7357d67e6180a);



        circle_marker_a442ecaae4b8ae0baf8b4d2066c0153a.bindPopup(popup_a869e16d0f63976b082c3f7ce9d5ce21)
        ;




            var circle_marker_e9144ac8dbea619746fd8d9c49fe1419 = L.circleMarker(
                [28.5923949, 77.2366541],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_82281860b51b2aba6705a5d44597b6e8 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_ad2ac1e36fc764f6e88ef3d652fb6a02 = $(`&lt;div id=&quot;html_ad2ac1e36fc764f6e88ef3d652fb6a02&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Lodhi Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_82281860b51b2aba6705a5d44597b6e8.setContent(html_ad2ac1e36fc764f6e88ef3d652fb6a02);



        circle_marker_e9144ac8dbea619746fd8d9c49fe1419.bindPopup(popup_82281860b51b2aba6705a5d44597b6e8)
        ;




            var circle_marker_301de63e18198e90fa60c276326059e5 = L.circleMarker(
                [28.5054709, 77.2764802],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_d594edf7a1c3725569bd961863cae1ff = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_ffcbcbe639bae249a5c7a4fec275e0ef = $(`&lt;div id=&quot;html_ffcbcbe639bae249a5c7a4fec275e0ef&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: M.B. Road (Mehrauli – Badarpur Road)&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_d594edf7a1c3725569bd961863cae1ff.setContent(html_ffcbcbe639bae249a5c7a4fec275e0ef);



        circle_marker_301de63e18198e90fa60c276326059e5.bindPopup(popup_d594edf7a1c3725569bd961863cae1ff)
        ;




            var circle_marker_ca4b636103a6be62433d1f8f3434bef9 = L.circleMarker(
                [28.5054709, 77.2764802],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_8aaa409154c8023ee923f8e5b09fa1a1 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_38dddb877663a356195729a401fb0cf8 = $(`&lt;div id=&quot;html_38dddb877663a356195729a401fb0cf8&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: M.B. Road (Mehrauli – Badarpur Road)&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_8aaa409154c8023ee923f8e5b09fa1a1.setContent(html_38dddb877663a356195729a401fb0cf8);



        circle_marker_ca4b636103a6be62433d1f8f3434bef9.bindPopup(popup_8aaa409154c8023ee923f8e5b09fa1a1)
        ;




            var circle_marker_8b4dc73213e83d642ef849faece15904 = L.circleMarker(
                [28.5054709, 77.2764802],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_aeefa0ad71bc1ce57803410dd9ffa851 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_cf0fbf984e711ad364c949e1cb3ed0b3 = $(`&lt;div id=&quot;html_cf0fbf984e711ad364c949e1cb3ed0b3&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: M.B. Road (Mehrauli – Badarpur Road)&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_aeefa0ad71bc1ce57803410dd9ffa851.setContent(html_cf0fbf984e711ad364c949e1cb3ed0b3);



        circle_marker_8b4dc73213e83d642ef849faece15904.bindPopup(popup_aeefa0ad71bc1ce57803410dd9ffa851)
        ;




            var circle_marker_498a7a2e1dfa17cd5221f8a1057ab6e5 = L.circleMarker(
                [28.5054709, 77.2764802],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_c294af294f9cf6d3718eb7ef539b88cd = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_9258400084df1c6b6224d9babb2e3182 = $(`&lt;div id=&quot;html_9258400084df1c6b6224d9babb2e3182&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: M.B. Road (Mehrauli – Badarpur Road)&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_c294af294f9cf6d3718eb7ef539b88cd.setContent(html_9258400084df1c6b6224d9babb2e3182);



        circle_marker_498a7a2e1dfa17cd5221f8a1057ab6e5.bindPopup(popup_c294af294f9cf6d3718eb7ef539b88cd)
        ;




            var circle_marker_dab0a29205119a0431dfbf9ff8302596 = L.circleMarker(
                [28.5054709, 77.2764802],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_d8287431979e1d0ad913f71b47acc493 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_379f5f2a2e1ee8515f6bc2cf64cc51f5 = $(`&lt;div id=&quot;html_379f5f2a2e1ee8515f6bc2cf64cc51f5&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: M.B. Road (Mehrauli – Badarpur Road)&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_d8287431979e1d0ad913f71b47acc493.setContent(html_379f5f2a2e1ee8515f6bc2cf64cc51f5);



        circle_marker_dab0a29205119a0431dfbf9ff8302596.bindPopup(popup_d8287431979e1d0ad913f71b47acc493)
        ;




            var circle_marker_dc7d3dba9a13d5f8777f9529fb99adce = L.circleMarker(
                [28.5054709, 77.2764802],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_08dd8da61772f7fd3f5a03aa9b6e92fe = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_89541c63521b26af15b934a7598eadff = $(`&lt;div id=&quot;html_89541c63521b26af15b934a7598eadff&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: M.B. Road (Mehrauli – Badarpur Road)&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_08dd8da61772f7fd3f5a03aa9b6e92fe.setContent(html_89541c63521b26af15b934a7598eadff);



        circle_marker_dc7d3dba9a13d5f8777f9529fb99adce.bindPopup(popup_08dd8da61772f7fd3f5a03aa9b6e92fe)
        ;




            var circle_marker_1919904fb7f91b434acff15d2bdfa24c = L.circleMarker(
                [28.5054709, 77.2764802],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_69b2cbc423982bd0c025fc122b034929 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_02fd60b1a6118ebd3d9b78b9506b8485 = $(`&lt;div id=&quot;html_02fd60b1a6118ebd3d9b78b9506b8485&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: M.B. Road (Mehrauli – Badarpur Road)&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_69b2cbc423982bd0c025fc122b034929.setContent(html_02fd60b1a6118ebd3d9b78b9506b8485);



        circle_marker_1919904fb7f91b434acff15d2bdfa24c.bindPopup(popup_69b2cbc423982bd0c025fc122b034929)
        ;




            var circle_marker_521654fa1c961829464e791bb80c62d1 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_60ebe3ba632a4601a333cbd0e4eaf865 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_531cf02a123d692115ec4bb8d8cbc34a = $(`&lt;div id=&quot;html_531cf02a123d692115ec4bb8d8cbc34a&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: M.G. Road (Mehrauli – Gurugram Road)&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_60ebe3ba632a4601a333cbd0e4eaf865.setContent(html_531cf02a123d692115ec4bb8d8cbc34a);



        circle_marker_521654fa1c961829464e791bb80c62d1.bindPopup(popup_60ebe3ba632a4601a333cbd0e4eaf865)
        ;




            var circle_marker_16346365a09bce4a2ddde95faf8b1497 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_bf306ccccbd026d42aeff8b6fb458a4f = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_a8622c3f618cad314fdc673cc84860ca = $(`&lt;div id=&quot;html_a8622c3f618cad314fdc673cc84860ca&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: M.G. Road (Mehrauli – Gurugram Road)&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_bf306ccccbd026d42aeff8b6fb458a4f.setContent(html_a8622c3f618cad314fdc673cc84860ca);



        circle_marker_16346365a09bce4a2ddde95faf8b1497.bindPopup(popup_bf306ccccbd026d42aeff8b6fb458a4f)
        ;




            var circle_marker_31d218b9c5cdb395783ab3a25ab08545 = L.circleMarker(
                [28.5473735, 77.1253446],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_fa1da6f596640e884682f80cfcf8175f = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_ab4eae3e1a5011492508642f0477e940 = $(`&lt;div id=&quot;html_ab4eae3e1a5011492508642f0477e940&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Mahipalpur Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_fa1da6f596640e884682f80cfcf8175f.setContent(html_ab4eae3e1a5011492508642f0477e940);



        circle_marker_31d218b9c5cdb395783ab3a25ab08545.bindPopup(popup_fa1da6f596640e884682f80cfcf8175f)
        ;




            var circle_marker_9318da8176ce3d6cef09c2d0cf9efe02 = L.circleMarker(
                [28.6068133, 77.2243737],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_9df4683d7dde76a010bea3ca025e285b = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_3f1be373b8bb367eb29c3622f0a384fb = $(`&lt;div id=&quot;html_3f1be373b8bb367eb29c3622f0a384fb&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Man Singh Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_9df4683d7dde76a010bea3ca025e285b.setContent(html_3f1be373b8bb367eb29c3622f0a384fb);



        circle_marker_9318da8176ce3d6cef09c2d0cf9efe02.bindPopup(popup_9df4683d7dde76a010bea3ca025e285b)
        ;




            var circle_marker_528daec39ffa4406907b126256cf1895 = L.circleMarker(
                [28.5070893, 77.3000619],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_3388570e7eb6ca05f79f38d7bcda428f = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_1f86337c07cc96430e81af608e0eb8b1 = $(`&lt;div id=&quot;html_1f86337c07cc96430e81af608e0eb8b1&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Mathura Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_3388570e7eb6ca05f79f38d7bcda428f.setContent(html_1f86337c07cc96430e81af608e0eb8b1);



        circle_marker_528daec39ffa4406907b126256cf1895.bindPopup(popup_3388570e7eb6ca05f79f38d7bcda428f)
        ;




            var circle_marker_e35c386e7c8faad569cc41564769aa9d = L.circleMarker(
                [28.5070893, 77.3000619],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_d0283a2c68f2668df6c2770c2bb9996c = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_2d4b4a19ae93a5973aec860a7529af7a = $(`&lt;div id=&quot;html_2d4b4a19ae93a5973aec860a7529af7a&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Mathura Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_d0283a2c68f2668df6c2770c2bb9996c.setContent(html_2d4b4a19ae93a5973aec860a7529af7a);



        circle_marker_e35c386e7c8faad569cc41564769aa9d.bindPopup(popup_d0283a2c68f2668df6c2770c2bb9996c)
        ;




            var circle_marker_6c33001f3d103847aafdeacb527d6c93 = L.circleMarker(
                [28.5070893, 77.3000619],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_833c933c3d5fc5e376ba31f0783d7ede = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_ce495423bfac19b4c91abebe119d618c = $(`&lt;div id=&quot;html_ce495423bfac19b4c91abebe119d618c&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Mathura Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_833c933c3d5fc5e376ba31f0783d7ede.setContent(html_ce495423bfac19b4c91abebe119d618c);



        circle_marker_6c33001f3d103847aafdeacb527d6c93.bindPopup(popup_833c933c3d5fc5e376ba31f0783d7ede)
        ;




            var circle_marker_950cf61b3cd9d0205bdcaee105e4b38f = L.circleMarker(
                [28.5070893, 77.3000619],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_942e4d6e6c059f8b50ee45084daa631f = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_95436fca6dd53c25fcdc9133a7f73148 = $(`&lt;div id=&quot;html_95436fca6dd53c25fcdc9133a7f73148&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Mathura Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_942e4d6e6c059f8b50ee45084daa631f.setContent(html_95436fca6dd53c25fcdc9133a7f73148);



        circle_marker_950cf61b3cd9d0205bdcaee105e4b38f.bindPopup(popup_942e4d6e6c059f8b50ee45084daa631f)
        ;




            var circle_marker_0782dc225e82c1b4f21d219b2ebfeafe = L.circleMarker(
                [28.5070893, 77.3000619],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_71862d0f1ce3a3c9c269faa7c47a4b3f = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_59b7eb597207ea19a4acca99f4395d22 = $(`&lt;div id=&quot;html_59b7eb597207ea19a4acca99f4395d22&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Mathura Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_71862d0f1ce3a3c9c269faa7c47a4b3f.setContent(html_59b7eb597207ea19a4acca99f4395d22);



        circle_marker_0782dc225e82c1b4f21d219b2ebfeafe.bindPopup(popup_71862d0f1ce3a3c9c269faa7c47a4b3f)
        ;




            var circle_marker_f643d2bd15d5b8a46f9caa1866dc4e1a = L.circleMarker(
                [28.6101186, 77.2213509],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_8a4169a9365ecb84bdc892130f94affa = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_77588e7afed8001576201ff83dbcc868 = $(`&lt;div id=&quot;html_77588e7afed8001576201ff83dbcc868&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Maulana Azad Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_8a4169a9365ecb84bdc892130f94affa.setContent(html_77588e7afed8001576201ff83dbcc868);



        circle_marker_f643d2bd15d5b8a46f9caa1866dc4e1a.bindPopup(popup_8a4169a9365ecb84bdc892130f94affa)
        ;




            var circle_marker_7d3d046cc38beeff29543fade632e265 = L.circleMarker(
                [28.6334521, 77.2266682],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_e179ab99b602f1efc725b3572c60c093 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_f1b02c7bb8bf4a40a596fb20cdacc77f = $(`&lt;div id=&quot;html_f1b02c7bb8bf4a40a596fb20cdacc77f&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Minto Bridge Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_e179ab99b602f1efc725b3572c60c093.setContent(html_f1b02c7bb8bf4a40a596fb20cdacc77f);



        circle_marker_7d3d046cc38beeff29543fade632e265.bindPopup(popup_e179ab99b602f1efc725b3572c60c093)
        ;




            var circle_marker_c7863909ba6218d63e1b4398454d0aeb = L.circleMarker(
                [16.7770917, 96.1556933],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_54a3f8620a34faa4b3ab49f6ceb77ce1 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_943485c42cd2419dbf275e76a24b8d2a = $(`&lt;div id=&quot;html_943485c42cd2419dbf275e76a24b8d2a&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: MM Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_54a3f8620a34faa4b3ab49f6ceb77ce1.setContent(html_943485c42cd2419dbf275e76a24b8d2a);



        circle_marker_c7863909ba6218d63e1b4398454d0aeb.bindPopup(popup_54a3f8620a34faa4b3ab49f6ceb77ce1)
        ;




            var circle_marker_85f8428393738c63a0a84eb4f9ba22e8 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_3bcff7db32db956a7d6e9848d841771b = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_483d4fcd6bcc8536984d72684edabfab = $(`&lt;div id=&quot;html_483d4fcd6bcc8536984d72684edabfab&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Mother Teresa Crescent Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_3bcff7db32db956a7d6e9848d841771b.setContent(html_483d4fcd6bcc8536984d72684edabfab);



        circle_marker_85f8428393738c63a0a84eb4f9ba22e8.bindPopup(popup_3bcff7db32db956a7d6e9848d841771b)
        ;




            var circle_marker_874b15bbf58b3dbc8190b15d0376e333 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_e8e855023dcb94b73b28bff3a6784be0 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_0d4699832175db715ed3aa25f886e269 = $(`&lt;div id=&quot;html_0d4699832175db715ed3aa25f886e269&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Mother Teresa Crescent Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_e8e855023dcb94b73b28bff3a6784be0.setContent(html_0d4699832175db715ed3aa25f886e269);



        circle_marker_874b15bbf58b3dbc8190b15d0376e333.bindPopup(popup_e8e855023dcb94b73b28bff3a6784be0)
        ;




            var circle_marker_f04678f162a3bcd0d048b46d831fd621 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_3cf4a1fa8764fcc7577c0c7494ac4b50 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_ffa96e48bfebef99fe90b0d6035d4df2 = $(`&lt;div id=&quot;html_ffa96e48bfebef99fe90b0d6035d4df2&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Mother Teresa Crescent Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_3cf4a1fa8764fcc7577c0c7494ac4b50.setContent(html_ffa96e48bfebef99fe90b0d6035d4df2);



        circle_marker_f04678f162a3bcd0d048b46d831fd621.bindPopup(popup_3cf4a1fa8764fcc7577c0c7494ac4b50)
        ;




            var circle_marker_09fb5e86a2312c11449afe788dee7baf = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_e3956b93f653d1f8074ddd8d43df9265 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_191093038b23fd823f5aeae05390515b = $(`&lt;div id=&quot;html_191093038b23fd823f5aeae05390515b&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Mother Teresa Crescent Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_e3956b93f653d1f8074ddd8d43df9265.setContent(html_191093038b23fd823f5aeae05390515b);



        circle_marker_09fb5e86a2312c11449afe788dee7baf.bindPopup(popup_e3956b93f653d1f8074ddd8d43df9265)
        ;




            var circle_marker_979561b45693b42bfcd3c968ba227c25 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_f8641883c8aaabbc2d11a6da7458fffa = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_8c5017ca158e6597b4c0df5a7f3cf980 = $(`&lt;div id=&quot;html_8c5017ca158e6597b4c0df5a7f3cf980&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Mother Teresa Crescent Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_f8641883c8aaabbc2d11a6da7458fffa.setContent(html_8c5017ca158e6597b4c0df5a7f3cf980);



        circle_marker_979561b45693b42bfcd3c968ba227c25.bindPopup(popup_f8641883c8aaabbc2d11a6da7458fffa)
        ;




            var circle_marker_4a9987ac5d83a924781f7eb6e90f34b8 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_292f98b269b84b745f399fee5182defb = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_c71992645b136effa8995179d113f028 = $(`&lt;div id=&quot;html_c71992645b136effa8995179d113f028&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Mother Teresa Crescent Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_292f98b269b84b745f399fee5182defb.setContent(html_c71992645b136effa8995179d113f028);



        circle_marker_4a9987ac5d83a924781f7eb6e90f34b8.bindPopup(popup_292f98b269b84b745f399fee5182defb)
        ;




            var circle_marker_90ef4f6977eeca97bc6f72e788a08d63 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_db6ea365ce461627a883a52065fdc7b8 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_cba4bf5f6279a182c560f44551c1fc7b = $(`&lt;div id=&quot;html_cba4bf5f6279a182c560f44551c1fc7b&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Moti Lal Nehru Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_db6ea365ce461627a883a52065fdc7b8.setContent(html_cba4bf5f6279a182c560f44551c1fc7b);



        circle_marker_90ef4f6977eeca97bc6f72e788a08d63.bindPopup(popup_db6ea365ce461627a883a52065fdc7b8)
        ;




            var circle_marker_3264179f628a79c9e1409c7fc6caeaf3 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_bdedb9654155d3435283f79c56973c7c = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_79fb9f0f5b0a77f364b1f4f522cbb0f8 = $(`&lt;div id=&quot;html_79fb9f0f5b0a77f364b1f4f522cbb0f8&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Mubarakpur Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_bdedb9654155d3435283f79c56973c7c.setContent(html_79fb9f0f5b0a77f364b1f4f522cbb0f8);



        circle_marker_3264179f628a79c9e1409c7fc6caeaf3.bindPopup(popup_bdedb9654155d3435283f79c56973c7c)
        ;




            var circle_marker_dec2dc40f39a9b022d332719b9c37820 = L.circleMarker(
                [28.6636007, 76.9446751],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_c6f28d88baca0fbd6a0c8ce4ff9f67b8 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_184e2c1066404fbdba648b12ffd2b88e = $(`&lt;div id=&quot;html_184e2c1066404fbdba648b12ffd2b88e&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Najafgarh – Bahadurgarh Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_c6f28d88baca0fbd6a0c8ce4ff9f67b8.setContent(html_184e2c1066404fbdba648b12ffd2b88e);



        circle_marker_dec2dc40f39a9b022d332719b9c37820.bindPopup(popup_c6f28d88baca0fbd6a0c8ce4ff9f67b8)
        ;




            var circle_marker_60eb55dbd06de6f9797f1d4d66beec76 = L.circleMarker(
                [28.5354329, 77.0445902],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_6b64c24a1665a10f93c452040e58e355 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_f0b8f2f05e76933e83911b0a5b3cef1d = $(`&lt;div id=&quot;html_f0b8f2f05e76933e83911b0a5b3cef1d&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Najafgarh – Bijwasan Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_6b64c24a1665a10f93c452040e58e355.setContent(html_f0b8f2f05e76933e83911b0a5b3cef1d);



        circle_marker_60eb55dbd06de6f9797f1d4d66beec76.bindPopup(popup_6b64c24a1665a10f93c452040e58e355)
        ;




            var circle_marker_a3397bc26805dffd2ba3668239ad81e6 = L.circleMarker(
                [28.5354329, 77.0445902],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_32908370e6f1de1d259d51171fa8347d = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_8f909f3481b2fc0a2903e6a5a0179004 = $(`&lt;div id=&quot;html_8f909f3481b2fc0a2903e6a5a0179004&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Najafgarh – Bijwasan Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_32908370e6f1de1d259d51171fa8347d.setContent(html_8f909f3481b2fc0a2903e6a5a0179004);



        circle_marker_a3397bc26805dffd2ba3668239ad81e6.bindPopup(popup_32908370e6f1de1d259d51171fa8347d)
        ;




            var circle_marker_358782bad72c5c8af273140d192731c9 = L.circleMarker(
                [28.5354329, 77.0445902],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_40dbda6b701fe7dba479bc3ffb7259da = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_b11416ed4dcf196362fe379ec88bf888 = $(`&lt;div id=&quot;html_b11416ed4dcf196362fe379ec88bf888&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Najafgarh – Bijwasan Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_40dbda6b701fe7dba479bc3ffb7259da.setContent(html_b11416ed4dcf196362fe379ec88bf888);



        circle_marker_358782bad72c5c8af273140d192731c9.bindPopup(popup_40dbda6b701fe7dba479bc3ffb7259da)
        ;




            var circle_marker_329687dde71ea8e35e452399616cf918 = L.circleMarker(
                [28.5354599, 77.0443968],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_25e573f214a926fc632040db9181f8f0 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_93e7962e6a2aaaaa813601d9726eaf03 = $(`&lt;div id=&quot;html_93e7962e6a2aaaaa813601d9726eaf03&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Najafgarh – Bijwasan Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_25e573f214a926fc632040db9181f8f0.setContent(html_93e7962e6a2aaaaa813601d9726eaf03);



        circle_marker_329687dde71ea8e35e452399616cf918.bindPopup(popup_25e573f214a926fc632040db9181f8f0)
        ;




            var circle_marker_4b9322c8f50571f08107ab0e359e4db7 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_920e94dc6a18b24635789079e5482073 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_55913f4f5cc488c505471466de29a6eb = $(`&lt;div id=&quot;html_55913f4f5cc488c505471466de29a6eb&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Najafgarh Firni Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_920e94dc6a18b24635789079e5482073.setContent(html_55913f4f5cc488c505471466de29a6eb);



        circle_marker_4b9322c8f50571f08107ab0e359e4db7.bindPopup(popup_920e94dc6a18b24635789079e5482073)
        ;




            var circle_marker_029c4b2b709f89333650a3ee7670f445 = L.circleMarker(
                [28.6129456, 77.3008496],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_fa7108deda1d7f6f98d88d36e46594e4 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_28b39faed22a1c6bf96b26479764758c = $(`&lt;div id=&quot;html_28b39faed22a1c6bf96b26479764758c&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Najafgarh Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_fa7108deda1d7f6f98d88d36e46594e4.setContent(html_28b39faed22a1c6bf96b26479764758c);



        circle_marker_029c4b2b709f89333650a3ee7670f445.bindPopup(popup_fa7108deda1d7f6f98d88d36e46594e4)
        ;




            var circle_marker_144269f02ea2226db25926356e8f3e15 = L.circleMarker(
                [28.6129456, 77.3008496],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_3f6ae5a13cc3e0106f9a6dd8dd068a4a = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_5de500a0b061eee153a5d6f3a9c5f475 = $(`&lt;div id=&quot;html_5de500a0b061eee153a5d6f3a9c5f475&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Najafgarh Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_3f6ae5a13cc3e0106f9a6dd8dd068a4a.setContent(html_5de500a0b061eee153a5d6f3a9c5f475);



        circle_marker_144269f02ea2226db25926356e8f3e15.bindPopup(popup_3f6ae5a13cc3e0106f9a6dd8dd068a4a)
        ;




            var circle_marker_3d1adbc6f67fb8ae57b746ae4a226ed1 = L.circleMarker(
                [28.6129456, 77.3008496],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_dd97c599ab154f69c9a1beade644072e = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_dda5d1b6111558ebe61a6ec9b474babf = $(`&lt;div id=&quot;html_dda5d1b6111558ebe61a6ec9b474babf&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Najafgarh Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_dd97c599ab154f69c9a1beade644072e.setContent(html_dda5d1b6111558ebe61a6ec9b474babf);



        circle_marker_3d1adbc6f67fb8ae57b746ae4a226ed1.bindPopup(popup_dd97c599ab154f69c9a1beade644072e)
        ;




            var circle_marker_a503b466809683faec316c6ec8ab1b30 = L.circleMarker(
                [28.6129456, 77.3008496],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_581b62d8ba8c631515fc3de974a9c213 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_389b85aedbf9e7e4f38ab7b986be0176 = $(`&lt;div id=&quot;html_389b85aedbf9e7e4f38ab7b986be0176&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Najafgarh Road&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_581b62d8ba8c631515fc3de974a9c213.setContent(html_389b85aedbf9e7e4f38ab7b986be0176);



        circle_marker_a503b466809683faec316c6ec8ab1b30.bindPopup(popup_581b62d8ba8c631515fc3de974a9c213)
        ;




            var circle_marker_ab603d0ea86374777bd7ba4fb5ab2d3e = L.circleMarker(
                [28.6436083, 77.0210542],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_8f384e1d9857c3d31adeee250ebb8b96 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_ead538364a75efd64a0690c1cf250cee = $(`&lt;div id=&quot;html_ead538364a75efd64a0690c1cf250cee&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Nangloi – Najafgarh Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_8f384e1d9857c3d31adeee250ebb8b96.setContent(html_ead538364a75efd64a0690c1cf250cee);



        circle_marker_ab603d0ea86374777bd7ba4fb5ab2d3e.bindPopup(popup_8f384e1d9857c3d31adeee250ebb8b96)
        ;




            var circle_marker_4125a627211b9dbba4dd22e80fd3718f = L.circleMarker(
                [28.6436083, 77.0210542],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_aef87a1da091fc1d451c62a5b2a4d14d = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_fee15b759fc9d174f7bceac8b0bd2d91 = $(`&lt;div id=&quot;html_fee15b759fc9d174f7bceac8b0bd2d91&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Nangloi – Najafgarh Road&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_aef87a1da091fc1d451c62a5b2a4d14d.setContent(html_fee15b759fc9d174f7bceac8b0bd2d91);



        circle_marker_4125a627211b9dbba4dd22e80fd3718f.bindPopup(popup_aef87a1da091fc1d451c62a5b2a4d14d)
        ;




            var circle_marker_86952d2de563d7ef04bd7e5c995bc426 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_3cac96b6505f83c1a3154dc5e29a6ccb = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_f43f49e1afd117c0ae709011e6f2efcd = $(`&lt;div id=&quot;html_f43f49e1afd117c0ae709011e6f2efcd&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: NH-1&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_3cac96b6505f83c1a3154dc5e29a6ccb.setContent(html_f43f49e1afd117c0ae709011e6f2efcd);



        circle_marker_86952d2de563d7ef04bd7e5c995bc426.bindPopup(popup_3cac96b6505f83c1a3154dc5e29a6ccb)
        ;




            var circle_marker_291ad7b4bbd117b2d6c55b3d2d7bcdf5 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_06849a0699add687f87bf29fedba4a26 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_37f40f9ec7be9ae9a5873699da53e0a3 = $(`&lt;div id=&quot;html_37f40f9ec7be9ae9a5873699da53e0a3&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: NH-24&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_06849a0699add687f87bf29fedba4a26.setContent(html_37f40f9ec7be9ae9a5873699da53e0a3);



        circle_marker_291ad7b4bbd117b2d6c55b3d2d7bcdf5.bindPopup(popup_06849a0699add687f87bf29fedba4a26)
        ;




            var circle_marker_944f6c6736681e72274b0aa46e6ccafd = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_e79255ef51e99f95d9442a35c7c3b609 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_2a06de5fbd26e4d6dce096d8d249b353 = $(`&lt;div id=&quot;html_2a06de5fbd26e4d6dce096d8d249b353&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: NH-8&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_e79255ef51e99f95d9442a35c7c3b609.setContent(html_2a06de5fbd26e4d6dce096d8d249b353);



        circle_marker_944f6c6736681e72274b0aa46e6ccafd.bindPopup(popup_e79255ef51e99f95d9442a35c7c3b609)
        ;




            var circle_marker_460bfc68eea89f0e333348ae76ced039 = L.circleMarker(
                [28.6983598, 77.3105903],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_ff6fc387661820c6384898252e865ebd = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_91e7173b3f03fda019f1d7438fa192c1 = $(`&lt;div id=&quot;html_91e7173b3f03fda019f1d7438fa192c1&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: NH-9 (NH-24)&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_ff6fc387661820c6384898252e865ebd.setContent(html_91e7173b3f03fda019f1d7438fa192c1);



        circle_marker_460bfc68eea89f0e333348ae76ced039.bindPopup(popup_ff6fc387661820c6384898252e865ebd)
        ;




            var circle_marker_757f849e5e0505dfe45dc5d3fa63b708 = L.circleMarker(
                [28.6981652, 77.0608013],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_43779682c8adae927572a981c996c1cb = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_234a375d6b8f34d9d069c0f10104409c = $(`&lt;div id=&quot;html_234a375d6b8f34d9d069c0f10104409c&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Nithari Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_43779682c8adae927572a981c996c1cb.setContent(html_234a375d6b8f34d9d069c0f10104409c);



        circle_marker_757f849e5e0505dfe45dc5d3fa63b708.bindPopup(popup_43779682c8adae927572a981c996c1cb)
        ;




            var circle_marker_23f6d0427b723ddf58c3acb43c8e1da1 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_76403fa1a6dd27b0b82e306d8237c0df = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_e59b73cee63544fe8d41f14b7520debd = $(`&lt;div id=&quot;html_e59b73cee63544fe8d41f14b7520debd&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Nitya Nand Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_76403fa1a6dd27b0b82e306d8237c0df.setContent(html_e59b73cee63544fe8d41f14b7520debd);



        circle_marker_23f6d0427b723ddf58c3acb43c8e1da1.bindPopup(popup_76403fa1a6dd27b0b82e306d8237c0df)
        ;




            var circle_marker_a26a70976a1b2f8b89b7360ee0928cf8 = L.circleMarker(
                [28.669713, 77.1673574],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_b285c7802265189ac34a553248e4ee8e = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_38b3073c926332fa9f0970d94845bad4 = $(`&lt;div id=&quot;html_38b3073c926332fa9f0970d94845bad4&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Old Rohtak Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_b285c7802265189ac34a553248e4ee8e.setContent(html_38b3073c926332fa9f0970d94845bad4);



        circle_marker_a26a70976a1b2f8b89b7360ee0928cf8.bindPopup(popup_b285c7802265189ac34a553248e4ee8e)
        ;




            var circle_marker_952b6a8ec5275a2e75ead2047a4e4468 = L.circleMarker(
                [28.5492511, 77.186917],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_ae5b1f7660b23adfae821947782797f0 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_5e8953bcd1a791101306759db0e75051 = $(`&lt;div id=&quot;html_5e8953bcd1a791101306759db0e75051&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Outer Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_ae5b1f7660b23adfae821947782797f0.setContent(html_5e8953bcd1a791101306759db0e75051);



        circle_marker_952b6a8ec5275a2e75ead2047a4e4468.bindPopup(popup_ae5b1f7660b23adfae821947782797f0)
        ;




            var circle_marker_868e0892d4759cd6d513cb4e538ee9ee = L.circleMarker(
                [28.5492511, 77.186917],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_cc6b468597da62a642464d80cc0f0105 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_ddd3d93b22df744e8a0871caea9c719b = $(`&lt;div id=&quot;html_ddd3d93b22df744e8a0871caea9c719b&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Outer Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_cc6b468597da62a642464d80cc0f0105.setContent(html_ddd3d93b22df744e8a0871caea9c719b);



        circle_marker_868e0892d4759cd6d513cb4e538ee9ee.bindPopup(popup_cc6b468597da62a642464d80cc0f0105)
        ;




            var circle_marker_367e99f8d556516cd65e93fa8b127fe5 = L.circleMarker(
                [28.5492511, 77.186917],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_df9a94d365add4de44364c6abb998eeb = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_f823dc2cf0cffa55df49a12facfe4a31 = $(`&lt;div id=&quot;html_f823dc2cf0cffa55df49a12facfe4a31&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Outer Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_df9a94d365add4de44364c6abb998eeb.setContent(html_f823dc2cf0cffa55df49a12facfe4a31);



        circle_marker_367e99f8d556516cd65e93fa8b127fe5.bindPopup(popup_df9a94d365add4de44364c6abb998eeb)
        ;




            var circle_marker_dfa650d46e1de04fcb9b5ffa9228992c = L.circleMarker(
                [28.5492511, 77.186917],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_0d049f49731e85cc596ce79ff13e5f2b = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_7d203c14671acbbea80b4877cad0062c = $(`&lt;div id=&quot;html_7d203c14671acbbea80b4877cad0062c&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Outer Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_0d049f49731e85cc596ce79ff13e5f2b.setContent(html_7d203c14671acbbea80b4877cad0062c);



        circle_marker_dfa650d46e1de04fcb9b5ffa9228992c.bindPopup(popup_0d049f49731e85cc596ce79ff13e5f2b)
        ;




            var circle_marker_382f6addda13b023cfef70cc025e0d2d = L.circleMarker(
                [28.5492511, 77.186917],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_ae1801d821a8ee83d206e7cc8a8f2353 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_67aec478c1ba9e6e90199d0987e556d8 = $(`&lt;div id=&quot;html_67aec478c1ba9e6e90199d0987e556d8&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Outer Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_ae1801d821a8ee83d206e7cc8a8f2353.setContent(html_67aec478c1ba9e6e90199d0987e556d8);



        circle_marker_382f6addda13b023cfef70cc025e0d2d.bindPopup(popup_ae1801d821a8ee83d206e7cc8a8f2353)
        ;




            var circle_marker_18c70c19f515ec47c0c98b4576302cc5 = L.circleMarker(
                [28.5492511, 77.186917],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_e2fb1ef6e69d82a7f55f532ebd232507 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_252f7149fc7693478330b5e69b37cd73 = $(`&lt;div id=&quot;html_252f7149fc7693478330b5e69b37cd73&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Outer Ring Road&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_e2fb1ef6e69d82a7f55f532ebd232507.setContent(html_252f7149fc7693478330b5e69b37cd73);



        circle_marker_18c70c19f515ec47c0c98b4576302cc5.bindPopup(popup_e2fb1ef6e69d82a7f55f532ebd232507)
        ;




            var circle_marker_5346698ed99652c5fb9006a54d975684 = L.circleMarker(
                [28.6056309, 77.1172974],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_cbd85128fde38272cb38759ca7fb6821 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_784bdb6daf6574c9df538a6f9eebc493 = $(`&lt;div id=&quot;html_784bdb6daf6574c9df538a6f9eebc493&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Pankha Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_cbd85128fde38272cb38759ca7fb6821.setContent(html_784bdb6daf6574c9df538a6f9eebc493);



        circle_marker_5346698ed99652c5fb9006a54d975684.bindPopup(popup_cbd85128fde38272cb38759ca7fb6821)
        ;




            var circle_marker_7b8e41e11b57e0b73bec9698abc3c28b = L.circleMarker(
                [28.6445708, 77.1698434],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_9c8e85cb5b4ef7bcef644adff3184018 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_00cc8082fa4048bd8e1a4f3e0a762b8c = $(`&lt;div id=&quot;html_00cc8082fa4048bd8e1a4f3e0a762b8c&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Patel Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_9c8e85cb5b4ef7bcef644adff3184018.setContent(html_00cc8082fa4048bd8e1a4f3e0a762b8c);



        circle_marker_7b8e41e11b57e0b73bec9698abc3c28b.bindPopup(popup_9c8e85cb5b4ef7bcef644adff3184018)
        ;




            var circle_marker_3c594d0054465c3c1000bf4532ddf8d7 = L.circleMarker(
                [28.6445708, 77.1698434],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_083b60360eaf1925b2a03dc07de774f0 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_5a01d3e24e78474eb4b0bdd67e6cba6e = $(`&lt;div id=&quot;html_5a01d3e24e78474eb4b0bdd67e6cba6e&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Patel Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_083b60360eaf1925b2a03dc07de774f0.setContent(html_5a01d3e24e78474eb4b0bdd67e6cba6e);



        circle_marker_3c594d0054465c3c1000bf4532ddf8d7.bindPopup(popup_083b60360eaf1925b2a03dc07de774f0)
        ;




            var circle_marker_874ac265fc2458740c56ff3c8eb8df43 = L.circleMarker(
                [28.6441243, 77.1902318],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_54d32cdfe75c96563c992fa30b08165f = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_039aaa8386cdd49ef4e62302bf8c600f = $(`&lt;div id=&quot;html_039aaa8386cdd49ef4e62302bf8c600f&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Pusa Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_54d32cdfe75c96563c992fa30b08165f.setContent(html_039aaa8386cdd49ef4e62302bf8c600f);



        circle_marker_874ac265fc2458740c56ff3c8eb8df43.bindPopup(popup_54d32cdfe75c96563c992fa30b08165f)
        ;




            var circle_marker_37ee556f046b965ece4fbc546a5c00f5 = L.circleMarker(
                [28.6219572, 77.2132402],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_527e250b95b5a17d2895c03b1a477233 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_a1e454275772388a33c016b95ff650ff = $(`&lt;div id=&quot;html_a1e454275772388a33c016b95ff650ff&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Rafi Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_527e250b95b5a17d2895c03b1a477233.setContent(html_a1e454275772388a33c016b95ff650ff);



        circle_marker_37ee556f046b965ece4fbc546a5c00f5.bindPopup(popup_527e250b95b5a17d2895c03b1a477233)
        ;




            var circle_marker_4ec881b195513a9bf45fd0e7f4401016 = L.circleMarker(
                [28.6219572, 77.2132402],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_c18bf05c465456c11f68a43e55dec972 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_fc860ac38d9f3cfb043fd547d97c423e = $(`&lt;div id=&quot;html_fc860ac38d9f3cfb043fd547d97c423e&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Rafi Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_c18bf05c465456c11f68a43e55dec972.setContent(html_fc860ac38d9f3cfb043fd547d97c423e);



        circle_marker_4ec881b195513a9bf45fd0e7f4401016.bindPopup(popup_c18bf05c465456c11f68a43e55dec972)
        ;




            var circle_marker_adb12d98ffc9ba9d81956e512ff86d0d = L.circleMarker(
                [28.6219572, 77.2132402],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_0cb008da3baea7a0eb6ee4bb2353e5b2 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_aefc0fe328a6eca5a4d1e0862cf25e84 = $(`&lt;div id=&quot;html_aefc0fe328a6eca5a4d1e0862cf25e84&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Rafi Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_0cb008da3baea7a0eb6ee4bb2353e5b2.setContent(html_aefc0fe328a6eca5a4d1e0862cf25e84);



        circle_marker_adb12d98ffc9ba9d81956e512ff86d0d.bindPopup(popup_0cb008da3baea7a0eb6ee4bb2353e5b2)
        ;




            var circle_marker_8ac8be60afcbf7a1ec77aa6f9f48b27f = L.circleMarker(
                [28.6175047, 77.2134895],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_f3a74595bf7b25ba0d1ea5209915e429 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_84d8e239b19371ca1376d0a060f6783d = $(`&lt;div id=&quot;html_84d8e239b19371ca1376d0a060f6783d&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Raisina Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_f3a74595bf7b25ba0d1ea5209915e429.setContent(html_84d8e239b19371ca1376d0a060f6783d);



        circle_marker_8ac8be60afcbf7a1ec77aa6f9f48b27f.bindPopup(popup_f3a74595bf7b25ba0d1ea5209915e429)
        ;




            var circle_marker_7d571d4519759c4a8f863ea393c6101c = L.circleMarker(
                [28.6175047, 77.2134895],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_3d37aae14d1d8058045773b89da7618a = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_43c918f6c95ede94fca041165f96e19e = $(`&lt;div id=&quot;html_43c918f6c95ede94fca041165f96e19e&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Raisina Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_3d37aae14d1d8058045773b89da7618a.setContent(html_43c918f6c95ede94fca041165f96e19e);



        circle_marker_7d571d4519759c4a8f863ea393c6101c.bindPopup(popup_3d37aae14d1d8058045773b89da7618a)
        ;




            var circle_marker_c3df946d7d342a6835dacf7d8f9ea2ed = L.circleMarker(
                [28.6175047, 77.2134895],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_31a775f02972085b9ac6480de4e54e65 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_8c73339d0d3590e1d1c8a2d69d17bdf0 = $(`&lt;div id=&quot;html_8c73339d0d3590e1d1c8a2d69d17bdf0&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Raisina Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_31a775f02972085b9ac6480de4e54e65.setContent(html_8c73339d0d3590e1d1c8a2d69d17bdf0);



        circle_marker_c3df946d7d342a6835dacf7d8f9ea2ed.bindPopup(popup_31a775f02972085b9ac6480de4e54e65)
        ;




            var circle_marker_51dc665ddc9ac1332e63f662f4c2637b = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_4dfba98cdaf3565ec427a2f980f1fdee = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_410f9e3b25f7e908f08091b8dce4da0b = $(`&lt;div id=&quot;html_410f9e3b25f7e908f08091b8dce4da0b&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Rajpath Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_4dfba98cdaf3565ec427a2f980f1fdee.setContent(html_410f9e3b25f7e908f08091b8dce4da0b);



        circle_marker_51dc665ddc9ac1332e63f662f4c2637b.bindPopup(popup_4dfba98cdaf3565ec427a2f980f1fdee)
        ;




            var circle_marker_40e684616d66dae643c91a7b198ae6e4 = L.circleMarker(
                [28.6281165, 77.1760868],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_d3f4a2957d1f5d8ebd9487e101b5b77b = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_7b7c8b36fa81ba30668ed2dacb893a01 = $(`&lt;div id=&quot;html_7b7c8b36fa81ba30668ed2dacb893a01&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ram Nath Vij Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_d3f4a2957d1f5d8ebd9487e101b5b77b.setContent(html_7b7c8b36fa81ba30668ed2dacb893a01);



        circle_marker_40e684616d66dae643c91a7b198ae6e4.bindPopup(popup_d3f4a2957d1f5d8ebd9487e101b5b77b)
        ;




            var circle_marker_02fc52eebb64f628411d0840162c210a = L.circleMarker(
                [28.6536636, 77.2044605],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_f97f0d323f440d70bce405a6144a009b = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_8196886b914a0821f81eb30bb2437e15 = $(`&lt;div id=&quot;html_8196886b914a0821f81eb30bb2437e15&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Rani Jhansi Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_f97f0d323f440d70bce405a6144a009b.setContent(html_8196886b914a0821f81eb30bb2437e15);



        circle_marker_02fc52eebb64f628411d0840162c210a.bindPopup(popup_f97f0d323f440d70bce405a6144a009b)
        ;




            var circle_marker_5a239d946be9ee3c4ae44b31850571fa = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_07c72ee20a99d9e8596ec52e657374c3 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_f2edd1721e08d46c5f58528a03d0c907 = $(`&lt;div id=&quot;html_f2edd1721e08d46c5f58528a03d0c907&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_07c72ee20a99d9e8596ec52e657374c3.setContent(html_f2edd1721e08d46c5f58528a03d0c907);



        circle_marker_5a239d946be9ee3c4ae44b31850571fa.bindPopup(popup_07c72ee20a99d9e8596ec52e657374c3)
        ;




            var circle_marker_50b5130d2fe2a8c76237c87fe381bd59 = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_ca184b6dd530fcd87d695c1b401c4f70 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_4cd8d38847dc1dfe3a17f2ea32926d9a = $(`&lt;div id=&quot;html_4cd8d38847dc1dfe3a17f2ea32926d9a&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_ca184b6dd530fcd87d695c1b401c4f70.setContent(html_4cd8d38847dc1dfe3a17f2ea32926d9a);



        circle_marker_50b5130d2fe2a8c76237c87fe381bd59.bindPopup(popup_ca184b6dd530fcd87d695c1b401c4f70)
        ;




            var circle_marker_6a0564c3e3e3e575a6f771225febb82c = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_0c35942fdda308dc015507077496a17f = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_97fc0163c6aa6b674431e5640aebd095 = $(`&lt;div id=&quot;html_97fc0163c6aa6b674431e5640aebd095&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_0c35942fdda308dc015507077496a17f.setContent(html_97fc0163c6aa6b674431e5640aebd095);



        circle_marker_6a0564c3e3e3e575a6f771225febb82c.bindPopup(popup_0c35942fdda308dc015507077496a17f)
        ;




            var circle_marker_7a51ca374d9d2af1e4782916eee4bca1 = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_451eddf585a2b202017a059af4a33d7f = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_065fd0a3c85b34d48c2556b30d81c1ed = $(`&lt;div id=&quot;html_065fd0a3c85b34d48c2556b30d81c1ed&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_451eddf585a2b202017a059af4a33d7f.setContent(html_065fd0a3c85b34d48c2556b30d81c1ed);



        circle_marker_7a51ca374d9d2af1e4782916eee4bca1.bindPopup(popup_451eddf585a2b202017a059af4a33d7f)
        ;




            var circle_marker_213f134d6ca2b5109e85ae0d2c16b426 = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_c373ee4714e3225a590d74e6f4f95df7 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_d8cc800ab7490f7430f6ee9f10e5b8fc = $(`&lt;div id=&quot;html_d8cc800ab7490f7430f6ee9f10e5b8fc&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_c373ee4714e3225a590d74e6f4f95df7.setContent(html_d8cc800ab7490f7430f6ee9f10e5b8fc);



        circle_marker_213f134d6ca2b5109e85ae0d2c16b426.bindPopup(popup_c373ee4714e3225a590d74e6f4f95df7)
        ;




            var circle_marker_93264f98afa8c41c5452d5f4b4f5aa4d = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_b5de91c41a90ffec6589539f7784bba1 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_4a332d5803086c25ff9b1b78f261abb9 = $(`&lt;div id=&quot;html_4a332d5803086c25ff9b1b78f261abb9&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_b5de91c41a90ffec6589539f7784bba1.setContent(html_4a332d5803086c25ff9b1b78f261abb9);



        circle_marker_93264f98afa8c41c5452d5f4b4f5aa4d.bindPopup(popup_b5de91c41a90ffec6589539f7784bba1)
        ;




            var circle_marker_8388ded2192dc69255bbb71d426c6312 = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_2b5794ba86afc70c3f06373979b26bb4 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_58c69baf62ee7443f76f6bfd56b0d12b = $(`&lt;div id=&quot;html_58c69baf62ee7443f76f6bfd56b0d12b&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_2b5794ba86afc70c3f06373979b26bb4.setContent(html_58c69baf62ee7443f76f6bfd56b0d12b);



        circle_marker_8388ded2192dc69255bbb71d426c6312.bindPopup(popup_2b5794ba86afc70c3f06373979b26bb4)
        ;




            var circle_marker_987a7f323c919f80311c88de59072cf6 = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_cdca88288009495a34e39d967d2f3bfa = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_1fc95820d4679f099f1975a7af1d1428 = $(`&lt;div id=&quot;html_1fc95820d4679f099f1975a7af1d1428&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_cdca88288009495a34e39d967d2f3bfa.setContent(html_1fc95820d4679f099f1975a7af1d1428);



        circle_marker_987a7f323c919f80311c88de59072cf6.bindPopup(popup_cdca88288009495a34e39d967d2f3bfa)
        ;




            var circle_marker_209387b1586fdb199e05555d1df5be15 = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_bc06ae4b2f359b92aa4148ebd185fab4 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_31db1b7682ac410c89c44511959543ba = $(`&lt;div id=&quot;html_31db1b7682ac410c89c44511959543ba&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_bc06ae4b2f359b92aa4148ebd185fab4.setContent(html_31db1b7682ac410c89c44511959543ba);



        circle_marker_209387b1586fdb199e05555d1df5be15.bindPopup(popup_bc06ae4b2f359b92aa4148ebd185fab4)
        ;




            var circle_marker_79c2ad3f5cf5ace38e0d4d7eccbc35d6 = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_e3c3f6afee941477cc79567cb1fc0c98 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_7dad78b8f63213c5162d10176f6430f8 = $(`&lt;div id=&quot;html_7dad78b8f63213c5162d10176f6430f8&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_e3c3f6afee941477cc79567cb1fc0c98.setContent(html_7dad78b8f63213c5162d10176f6430f8);



        circle_marker_79c2ad3f5cf5ace38e0d4d7eccbc35d6.bindPopup(popup_e3c3f6afee941477cc79567cb1fc0c98)
        ;




            var circle_marker_8191b6ce114ba2166c609f0b462e1a18 = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_b1313fb0c576552b0f04cf8fe77dd6d3 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_c65bf42f94116aab9f564fc3d137bbf6 = $(`&lt;div id=&quot;html_c65bf42f94116aab9f564fc3d137bbf6&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_b1313fb0c576552b0f04cf8fe77dd6d3.setContent(html_c65bf42f94116aab9f564fc3d137bbf6);



        circle_marker_8191b6ce114ba2166c609f0b462e1a18.bindPopup(popup_b1313fb0c576552b0f04cf8fe77dd6d3)
        ;




            var circle_marker_9d4a72cd4ec5e2a36d1fbb0ac6e3812f = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_3abf91b2f3899bdf81e7897ac362cf5c = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_ec9fe0c802bbe8619cfacea347385271 = $(`&lt;div id=&quot;html_ec9fe0c802bbe8619cfacea347385271&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_3abf91b2f3899bdf81e7897ac362cf5c.setContent(html_ec9fe0c802bbe8619cfacea347385271);



        circle_marker_9d4a72cd4ec5e2a36d1fbb0ac6e3812f.bindPopup(popup_3abf91b2f3899bdf81e7897ac362cf5c)
        ;




            var circle_marker_a0c1dc3f797b902abf491dcd288d17cf = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_276bfa16d78c39f1fc3973ec95100519 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_c2014bb266843bb663e242f334946846 = $(`&lt;div id=&quot;html_c2014bb266843bb663e242f334946846&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_276bfa16d78c39f1fc3973ec95100519.setContent(html_c2014bb266843bb663e242f334946846);



        circle_marker_a0c1dc3f797b902abf491dcd288d17cf.bindPopup(popup_276bfa16d78c39f1fc3973ec95100519)
        ;




            var circle_marker_8ac6100ae05cc3a81e21efc6ad2a7cf0 = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_15ee6fc233278697b44ac837321e0e47 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_5012eecd75f290409e102bdf4758876f = $(`&lt;div id=&quot;html_5012eecd75f290409e102bdf4758876f&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_15ee6fc233278697b44ac837321e0e47.setContent(html_5012eecd75f290409e102bdf4758876f);



        circle_marker_8ac6100ae05cc3a81e21efc6ad2a7cf0.bindPopup(popup_15ee6fc233278697b44ac837321e0e47)
        ;




            var circle_marker_e9bddc04cd62fb626e9a3593d96b7f19 = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_3ac9c87d73b81352030317d3da31c01b = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_b26c8c06b2a737801afb8acdf9d7d02e = $(`&lt;div id=&quot;html_b26c8c06b2a737801afb8acdf9d7d02e&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_3ac9c87d73b81352030317d3da31c01b.setContent(html_b26c8c06b2a737801afb8acdf9d7d02e);



        circle_marker_e9bddc04cd62fb626e9a3593d96b7f19.bindPopup(popup_3ac9c87d73b81352030317d3da31c01b)
        ;




            var circle_marker_4d230167c8853385526818c33ae54509 = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_763560081311cd01390beae09f0552e7 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_fbeefd4e7f6b532c099a068b60fa2a48 = $(`&lt;div id=&quot;html_fbeefd4e7f6b532c099a068b60fa2a48&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_763560081311cd01390beae09f0552e7.setContent(html_fbeefd4e7f6b532c099a068b60fa2a48);



        circle_marker_4d230167c8853385526818c33ae54509.bindPopup(popup_763560081311cd01390beae09f0552e7)
        ;




            var circle_marker_4ece04dd64fcf1ab58c63dda2c020687 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_c0fd2dd0de776d44f1a5f18b59324aa6 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_2475ae045f3a3646956e301ddef9b442 = $(`&lt;div id=&quot;html_2475ae045f3a3646956e301ddef9b442&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_c0fd2dd0de776d44f1a5f18b59324aa6.setContent(html_2475ae045f3a3646956e301ddef9b442);



        circle_marker_4ece04dd64fcf1ab58c63dda2c020687.bindPopup(popup_c0fd2dd0de776d44f1a5f18b59324aa6)
        ;




            var circle_marker_2c0342a1a1cd29dfc8a22815e66e4c5f = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_f5be4724517025e491275b70a5a95348 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_c4f1e8b6f3bc5e8dafa1a1f5eafea54e = $(`&lt;div id=&quot;html_c4f1e8b6f3bc5e8dafa1a1f5eafea54e&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_f5be4724517025e491275b70a5a95348.setContent(html_c4f1e8b6f3bc5e8dafa1a1f5eafea54e);



        circle_marker_2c0342a1a1cd29dfc8a22815e66e4c5f.bindPopup(popup_f5be4724517025e491275b70a5a95348)
        ;




            var circle_marker_d7aa2c1911f955ff8033b7fed8b951d7 = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_e00a5df8f1ba543faead07d05e501710 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_8bb6410f7736224dc3d771c62b0e36ad = $(`&lt;div id=&quot;html_8bb6410f7736224dc3d771c62b0e36ad&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_e00a5df8f1ba543faead07d05e501710.setContent(html_8bb6410f7736224dc3d771c62b0e36ad);



        circle_marker_d7aa2c1911f955ff8033b7fed8b951d7.bindPopup(popup_e00a5df8f1ba543faead07d05e501710)
        ;




            var circle_marker_2bf831e259ed9ddf5cb81a1d648e1fb5 = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_ceae424bdaad7019314ad51a7cfe73e3 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_f9d67a53e8ab21ad1ad4e16fbc16ab0e = $(`&lt;div id=&quot;html_f9d67a53e8ab21ad1ad4e16fbc16ab0e&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_ceae424bdaad7019314ad51a7cfe73e3.setContent(html_f9d67a53e8ab21ad1ad4e16fbc16ab0e);



        circle_marker_2bf831e259ed9ddf5cb81a1d648e1fb5.bindPopup(popup_ceae424bdaad7019314ad51a7cfe73e3)
        ;




            var circle_marker_48a5915e666a99662a69a969b4d4bdd4 = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_a06728075dcf572f4776907090017a05 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_4d83959b83cb92d9179197976d38645a = $(`&lt;div id=&quot;html_4d83959b83cb92d9179197976d38645a&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_a06728075dcf572f4776907090017a05.setContent(html_4d83959b83cb92d9179197976d38645a);



        circle_marker_48a5915e666a99662a69a969b4d4bdd4.bindPopup(popup_a06728075dcf572f4776907090017a05)
        ;




            var circle_marker_e91bfa0804831293b4c088a898a96329 = L.circleMarker(
                [28.6245376, 77.1351034],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_803689c71dc1f01acccbe61e0fe8d293 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_dd531cf7b206ff43bd401d5383062c14 = $(`&lt;div id=&quot;html_dd531cf7b206ff43bd401d5383062c14&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Ring Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_803689c71dc1f01acccbe61e0fe8d293.setContent(html_dd531cf7b206ff43bd401d5383062c14);



        circle_marker_e91bfa0804831293b4c088a898a96329.bindPopup(popup_803689c71dc1f01acccbe61e0fe8d293)
        ;




            var circle_marker_8e661440881af755e972a173e76c78d1 = L.circleMarker(
                [28.5966032, 77.0667811],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_52ccf50479b4e3eeb9432f96b10df0ac = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_f8e851a09cc296157091708a46cfcabf = $(`&lt;div id=&quot;html_f8e851a09cc296157091708a46cfcabf&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Road No. 201, Dwarka&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_52ccf50479b4e3eeb9432f96b10df0ac.setContent(html_f8e851a09cc296157091708a46cfcabf);



        circle_marker_8e661440881af755e972a173e76c78d1.bindPopup(popup_52ccf50479b4e3eeb9432f96b10df0ac)
        ;




            var circle_marker_3408758de3493f0245ba8aa3795ef06f = L.circleMarker(
                [12.911164, 77.6264504],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_10e875c1becf592802c0b4bb8e8ce015 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_8ea56b092c5afa352b2c1313209d01e9 = $(`&lt;div id=&quot;html_8ea56b092c5afa352b2c1313209d01e9&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Road No. 57&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_10e875c1becf592802c0b4bb8e8ce015.setContent(html_8ea56b092c5afa352b2c1313209d01e9);



        circle_marker_3408758de3493f0245ba8aa3795ef06f.bindPopup(popup_10e875c1becf592802c0b4bb8e8ce015)
        ;




            var circle_marker_9c5d4bde410a9f432fa54b9a62fac72c = L.circleMarker(
                [28.6822878, 77.0443619],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_d81bcb601c084a0834ae408c30b01144 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_f3add79db850e550ad5b96cb03cafb23 = $(`&lt;div id=&quot;html_f3add79db850e550ad5b96cb03cafb23&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Rohtak Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_d81bcb601c084a0834ae408c30b01144.setContent(html_f3add79db850e550ad5b96cb03cafb23);



        circle_marker_9c5d4bde410a9f432fa54b9a62fac72c.bindPopup(popup_d81bcb601c084a0834ae408c30b01144)
        ;




            var circle_marker_d078ee36378893d19056a5c2603c7062 = L.circleMarker(
                [28.6822878, 77.0443619],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_bb08d4fac1c4fcfcd80e650f7c185a51 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_09b461a29de0effeb7fbfd741af65b44 = $(`&lt;div id=&quot;html_09b461a29de0effeb7fbfd741af65b44&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Rohtak Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_bb08d4fac1c4fcfcd80e650f7c185a51.setContent(html_09b461a29de0effeb7fbfd741af65b44);



        circle_marker_d078ee36378893d19056a5c2603c7062.bindPopup(popup_bb08d4fac1c4fcfcd80e650f7c185a51)
        ;




            var circle_marker_7df308404e8a7b51e67ec704882e96e0 = L.circleMarker(
                [28.6822878, 77.0443619],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_5a0a5be4305bf6ab890409e44e423464 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_4977a53c11e4dbbe7730e8d30f279d92 = $(`&lt;div id=&quot;html_4977a53c11e4dbbe7730e8d30f279d92&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Rohtak Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_5a0a5be4305bf6ab890409e44e423464.setContent(html_4977a53c11e4dbbe7730e8d30f279d92);



        circle_marker_7df308404e8a7b51e67ec704882e96e0.bindPopup(popup_5a0a5be4305bf6ab890409e44e423464)
        ;




            var circle_marker_dc382f13d4a67b9633338fc1e457a73e = L.circleMarker(
                [28.6822878, 77.0443619],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_d9df36474dfad84e3768812196eb6947 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_a2d9cac7158e78604a13621e7a2708ed = $(`&lt;div id=&quot;html_a2d9cac7158e78604a13621e7a2708ed&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Rohtak Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_d9df36474dfad84e3768812196eb6947.setContent(html_a2d9cac7158e78604a13621e7a2708ed);



        circle_marker_dc382f13d4a67b9633338fc1e457a73e.bindPopup(popup_d9df36474dfad84e3768812196eb6947)
        ;




            var circle_marker_f68be1bfd82be52f37ff830c635592f1 = L.circleMarker(
                [28.6822878, 77.0443619],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_2d905acbc4790e4c44ea59f13be35420 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_fb7a467e1d30af05774a07e022502642 = $(`&lt;div id=&quot;html_fb7a467e1d30af05774a07e022502642&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Rohtak Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_2d905acbc4790e4c44ea59f13be35420.setContent(html_fb7a467e1d30af05774a07e022502642);



        circle_marker_f68be1bfd82be52f37ff830c635592f1.bindPopup(popup_2d905acbc4790e4c44ea59f13be35420)
        ;




            var circle_marker_d27c351d80b51b6023a673163fbc8abb = L.circleMarker(
                [28.6822878, 77.0443619],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_7971f3a92ce672065b346e7f86909b92 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_53955034e00af97b2794a6aca9bc9aab = $(`&lt;div id=&quot;html_53955034e00af97b2794a6aca9bc9aab&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Rohtak Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_7971f3a92ce672065b346e7f86909b92.setContent(html_53955034e00af97b2794a6aca9bc9aab);



        circle_marker_d27c351d80b51b6023a673163fbc8abb.bindPopup(popup_7971f3a92ce672065b346e7f86909b92)
        ;




            var circle_marker_8fb3f6f7ae789b9eaa17516d8637882e = L.circleMarker(
                [28.6822878, 77.0443619],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_6fe5c02a3d890fd383c3e02666383188 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_97ebce622fbe5a0d68e46135ad6b0cca = $(`&lt;div id=&quot;html_97ebce622fbe5a0d68e46135ad6b0cca&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Rohtak Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_6fe5c02a3d890fd383c3e02666383188.setContent(html_97ebce622fbe5a0d68e46135ad6b0cca);



        circle_marker_8fb3f6f7ae789b9eaa17516d8637882e.bindPopup(popup_6fe5c02a3d890fd383c3e02666383188)
        ;




            var circle_marker_2cffd72397bcf810cdb6c39ed675e6ce = L.circleMarker(
                [28.6822878, 77.0443619],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_303adea18c94d5e2afe11b3649ca0f5d = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_5146db01f6274f7d3e4828d976044833 = $(`&lt;div id=&quot;html_5146db01f6274f7d3e4828d976044833&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Rohtak Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_303adea18c94d5e2afe11b3649ca0f5d.setContent(html_5146db01f6274f7d3e4828d976044833);



        circle_marker_2cffd72397bcf810cdb6c39ed675e6ce.bindPopup(popup_303adea18c94d5e2afe11b3649ca0f5d)
        ;




            var circle_marker_4599de4a2cf22e99955ede594d4fc5f1 = L.circleMarker(
                [28.6822878, 77.0443619],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_1b17d73a95e361b25faf995c8e36f1b6 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_944c77350519395798911d9486139707 = $(`&lt;div id=&quot;html_944c77350519395798911d9486139707&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Rohtak Road&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_1b17d73a95e361b25faf995c8e36f1b6.setContent(html_944c77350519395798911d9486139707);



        circle_marker_4599de4a2cf22e99955ede594d4fc5f1.bindPopup(popup_1b17d73a95e361b25faf995c8e36f1b6)
        ;




            var circle_marker_f9bd9c31c606723a474cf60b62513943 = L.circleMarker(
                [28.6822878, 77.0443619],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_d53000b31bd43f23b50134f90aa0f8fe = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_c27f54b4bb9bd5ba0e00bdca406d30f7 = $(`&lt;div id=&quot;html_c27f54b4bb9bd5ba0e00bdca406d30f7&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Rohtak Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_d53000b31bd43f23b50134f90aa0f8fe.setContent(html_c27f54b4bb9bd5ba0e00bdca406d30f7);



        circle_marker_f9bd9c31c606723a474cf60b62513943.bindPopup(popup_d53000b31bd43f23b50134f90aa0f8fe)
        ;




            var circle_marker_8ee5b69fef7454ec4a4b4a6090cfaae1 = L.circleMarker(
                [28.6822878, 77.0443619],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_e2c32db1e230a1b57cba10eaf26d8d8d = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_f652f6d52e0dc9681d2fa802068bfc27 = $(`&lt;div id=&quot;html_f652f6d52e0dc9681d2fa802068bfc27&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Rohtak Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_e2c32db1e230a1b57cba10eaf26d8d8d.setContent(html_f652f6d52e0dc9681d2fa802068bfc27);



        circle_marker_8ee5b69fef7454ec4a4b4a6090cfaae1.bindPopup(popup_e2c32db1e230a1b57cba10eaf26d8d8d)
        ;




            var circle_marker_c618b3b1a69c137e43a1ab62efb9c5fe = L.circleMarker(
                [28.6822878, 77.0443619],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_e2f8a8f5f5930b426a7ea3ac245b7ef6 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_3f938cb1a0eea96acc9066f8bed475b5 = $(`&lt;div id=&quot;html_3f938cb1a0eea96acc9066f8bed475b5&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Rohtak Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_e2f8a8f5f5930b426a7ea3ac245b7ef6.setContent(html_3f938cb1a0eea96acc9066f8bed475b5);



        circle_marker_c618b3b1a69c137e43a1ab62efb9c5fe.bindPopup(popup_e2f8a8f5f5930b426a7ea3ac245b7ef6)
        ;




            var circle_marker_be0667216b7cd88bf97367323465d916 = L.circleMarker(
                [28.6195468, 77.209863],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_826464e62d5c4c881ec4f1fc824757b4 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_ac309363098f5ac7b8dae518fdb5152b = $(`&lt;div id=&quot;html_ac309363098f5ac7b8dae518fdb5152b&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Sansad Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_826464e62d5c4c881ec4f1fc824757b4.setContent(html_ac309363098f5ac7b8dae518fdb5152b);



        circle_marker_be0667216b7cd88bf97367323465d916.bindPopup(popup_826464e62d5c4c881ec4f1fc824757b4)
        ;




            var circle_marker_00df944f17079ce6c8aa225d103d00da = L.circleMarker(
                [28.6024772, 77.1827751],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_7a0a71ca18b214ac73c3b4ff3ae4b2aa = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_9dd43a649b206ce7df1dce152beb2c55 = $(`&lt;div id=&quot;html_9dd43a649b206ce7df1dce152beb2c55&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Sardar Patel Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_7a0a71ca18b214ac73c3b4ff3ae4b2aa.setContent(html_9dd43a649b206ce7df1dce152beb2c55);



        circle_marker_00df944f17079ce6c8aa225d103d00da.bindPopup(popup_7a0a71ca18b214ac73c3b4ff3ae4b2aa)
        ;




            var circle_marker_d412ceb823310798a67c1f1d3eddd70d = L.circleMarker(
                [28.6024772, 77.1827751],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_a91ecb13192af6bc05ae3141ec27ceae = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_d9893ba029f603199f079e67341a196f = $(`&lt;div id=&quot;html_d9893ba029f603199f079e67341a196f&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Sardar Patel Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_a91ecb13192af6bc05ae3141ec27ceae.setContent(html_d9893ba029f603199f079e67341a196f);



        circle_marker_d412ceb823310798a67c1f1d3eddd70d.bindPopup(popup_a91ecb13192af6bc05ae3141ec27ceae)
        ;




            var circle_marker_693e74268eeb168b2def9e5d72c5a2f2 = L.circleMarker(
                [28.6122442, 77.1043456],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_72be07adc3b3f128cdf0c11027235602 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_499696f7695b8678af20377bcd78e98d = $(`&lt;div id=&quot;html_499696f7695b8678af20377bcd78e98d&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Satguru Ram Singh Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_72be07adc3b3f128cdf0c11027235602.setContent(html_499696f7695b8678af20377bcd78e98d);



        circle_marker_693e74268eeb168b2def9e5d72c5a2f2.bindPopup(popup_72be07adc3b3f128cdf0c11027235602)
        ;




            var circle_marker_29a733139140eeb8d9ab0eacd0a49fbc = L.circleMarker(
                [28.6113508, 77.2299887],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_b4abac2233cfeccef01a428d672555dc = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_e68a709821a5d04e96da7bfdb2a8662d = $(`&lt;div id=&quot;html_e68a709821a5d04e96da7bfdb2a8662d&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Shahjahan Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_b4abac2233cfeccef01a428d672555dc.setContent(html_e68a709821a5d04e96da7bfdb2a8662d);



        circle_marker_29a733139140eeb8d9ab0eacd0a49fbc.bindPopup(popup_b4abac2233cfeccef01a428d672555dc)
        ;




            var circle_marker_4608c65a9f722e3d9fd8fc0cad1d0601 = L.circleMarker(
                [28.6265751, 77.19522],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_cdb30af376d4835066f14d6fec8fbd56 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_767d48d482763bffb2be1d89628acaf3 = $(`&lt;div id=&quot;html_767d48d482763bffb2be1d89628acaf3&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Shankar Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_cdb30af376d4835066f14d6fec8fbd56.setContent(html_767d48d482763bffb2be1d89628acaf3);



        circle_marker_4608c65a9f722e3d9fd8fc0cad1d0601.bindPopup(popup_cdb30af376d4835066f14d6fec8fbd56)
        ;




            var circle_marker_0fc86fdb1b9e28b8ab85ca2144271a14 = L.circleMarker(
                [28.609335, 77.2396558],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_d437cfde317213ddaadaea8febbba89b = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_2e70f24d43c80bda89695979f7307cbd = $(`&lt;div id=&quot;html_2e70f24d43c80bda89695979f7307cbd&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Sher Shah Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_d437cfde317213ddaadaea8febbba89b.setContent(html_2e70f24d43c80bda89695979f7307cbd);



        circle_marker_0fc86fdb1b9e28b8ab85ca2144271a14.bindPopup(popup_d437cfde317213ddaadaea8febbba89b)
        ;




            var circle_marker_9974e339dadf46b6a86bb3a71938889c = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_4365cfbc28cede5aced862256505e052 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_62d3362b38573c7c3452c414003e3351 = $(`&lt;div id=&quot;html_62d3362b38573c7c3452c414003e3351&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Shyama Prasad Mukherjee Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_4365cfbc28cede5aced862256505e052.setContent(html_62d3362b38573c7c3452c414003e3351);



        circle_marker_9974e339dadf46b6a86bb3a71938889c.bindPopup(popup_4365cfbc28cede5aced862256505e052)
        ;




            var circle_marker_f7a19c76af6bc6cfb29db40060b911bd = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_16914a759149995428a66e4bacb27819 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_09822e022296c5ff21e6379629f5e9e1 = $(`&lt;div id=&quot;html_09822e022296c5ff21e6379629f5e9e1&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Shyama Prasad Mukherjee Marg&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_16914a759149995428a66e4bacb27819.setContent(html_09822e022296c5ff21e6379629f5e9e1);



        circle_marker_f7a19c76af6bc6cfb29db40060b911bd.bindPopup(popup_16914a759149995428a66e4bacb27819)
        ;




            var circle_marker_cb7f278bed41dbba5af5c007f4532a32 = L.circleMarker(
                [28.5844558, 77.2248024],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_43b5cd626b2f8d376847f08ccbc20bf6 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_b8a53e4139e4ebfeed5e95cfde697c89 = $(`&lt;div id=&quot;html_b8a53e4139e4ebfeed5e95cfde697c89&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: South Avenue Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_43b5cd626b2f8d376847f08ccbc20bf6.setContent(html_b8a53e4139e4ebfeed5e95cfde697c89);



        circle_marker_cb7f278bed41dbba5af5c007f4532a32.bindPopup(popup_43b5cd626b2f8d376847f08ccbc20bf6)
        ;




            var circle_marker_eabb07bc611877069a66da018b82d4e5 = L.circleMarker(
                [28.4638104, 77.1862889],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_52953b43635b59e4842f715fdf15f2c9 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_4690f4d1e605671d316374c750631377 = $(`&lt;div id=&quot;html_4690f4d1e605671d316374c750631377&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: SSN Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_52953b43635b59e4842f715fdf15f2c9.setContent(html_4690f4d1e605671d316374c750631377);



        circle_marker_eabb07bc611877069a66da018b82d4e5.bindPopup(popup_52953b43635b59e4842f715fdf15f2c9)
        ;




            var circle_marker_4e9a827e5fc2bdc9ed35f0432fcd44d5 = L.circleMarker(
                [28.4638104, 77.1862889],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_b2f9e4d065ea5c66808b2221b61ecd92 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_41155bf9cef6e59c162af91cab789537 = $(`&lt;div id=&quot;html_41155bf9cef6e59c162af91cab789537&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: SSN Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_b2f9e4d065ea5c66808b2221b61ecd92.setContent(html_41155bf9cef6e59c162af91cab789537);



        circle_marker_4e9a827e5fc2bdc9ed35f0432fcd44d5.bindPopup(popup_b2f9e4d065ea5c66808b2221b61ecd92)
        ;




            var circle_marker_f3a7bc8fbbe788500f158dfccdb07dcf = L.circleMarker(
                [28.4638104, 77.1862889],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_6a73de919c8b6d83be7a5efbe991b24d = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_67a04aeaeb1d92690d70aad88f52a55a = $(`&lt;div id=&quot;html_67a04aeaeb1d92690d70aad88f52a55a&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: SSN Marg&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_6a73de919c8b6d83be7a5efbe991b24d.setContent(html_67a04aeaeb1d92690d70aad88f52a55a);



        circle_marker_f3a7bc8fbbe788500f158dfccdb07dcf.bindPopup(popup_6a73de919c8b6d83be7a5efbe991b24d)
        ;




            var circle_marker_220ceb2741ab49d84000c552e0c45d46 = L.circleMarker(
                [28.6074306, 77.2121723],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_aa2e5dfe6415629e90fbd02bc8a0549b = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_c20dd3bf38c187295d80720ebf255858 = $(`&lt;div id=&quot;html_c20dd3bf38c187295d80720ebf255858&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Sunheri Bagh Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_aa2e5dfe6415629e90fbd02bc8a0549b.setContent(html_c20dd3bf38c187295d80720ebf255858);



        circle_marker_220ceb2741ab49d84000c552e0c45d46.bindPopup(popup_aa2e5dfe6415629e90fbd02bc8a0549b)
        ;




            var circle_marker_c4dd19f5e094e150de267958fcdfc3aa = L.circleMarker(
                [28.5643571, 77.1785418],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_347ae04dadeaa65af0a4082c4ed2484f = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_18c3082ef72f8d17535d217f18a508b3 = $(`&lt;div id=&quot;html_18c3082ef72f8d17535d217f18a508b3&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Tamil Sangam Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_347ae04dadeaa65af0a4082c4ed2484f.setContent(html_18c3082ef72f8d17535d217f18a508b3);



        circle_marker_c4dd19f5e094e150de267958fcdfc3aa.bindPopup(popup_347ae04dadeaa65af0a4082c4ed2484f)
        ;




            var circle_marker_d9847c87250b38511c53a700a2351e79 = L.circleMarker(
                [28.5909181, 77.1291103],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_c847200ee31e3ddb02dbfd6dd61c2caf = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_b21252a77268b2427b0a8ecb8914481d = $(`&lt;div id=&quot;html_b21252a77268b2427b0a8ecb8914481d&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Thimayya Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_c847200ee31e3ddb02dbfd6dd61c2caf.setContent(html_b21252a77268b2427b0a8ecb8914481d);



        circle_marker_d9847c87250b38511c53a700a2351e79.bindPopup(popup_c847200ee31e3ddb02dbfd6dd61c2caf)
        ;




            var circle_marker_d1f1195afaa0bb9ecec857d9722a376d = L.circleMarker(
                [28.6143252, 77.232206],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_9a75e8fa94794662b4720135db14d20a = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_46d3c029b86ddb130bdc9340c6c84848 = $(`&lt;div id=&quot;html_46d3c029b86ddb130bdc9340c6c84848&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Tilak Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_9a75e8fa94794662b4720135db14d20a.setContent(html_46d3c029b86ddb130bdc9340c6c84848);



        circle_marker_d1f1195afaa0bb9ecec857d9722a376d.bindPopup(popup_9a75e8fa94794662b4720135db14d20a)
        ;




            var circle_marker_4ff8793b41004ca6b2a6b6181a63023a = L.circleMarker(
                [28.6143252, 77.232206],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_b79fb84456ae7fc9ba60ebece889e8f4 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_9e0801e768069477917f5b0949348123 = $(`&lt;div id=&quot;html_9e0801e768069477917f5b0949348123&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Tilak Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_b79fb84456ae7fc9ba60ebece889e8f4.setContent(html_9e0801e768069477917f5b0949348123);



        circle_marker_4ff8793b41004ca6b2a6b6181a63023a.bindPopup(popup_b79fb84456ae7fc9ba60ebece889e8f4)
        ;




            var circle_marker_676c5302059a896d7e7f98bb6ec35add = L.circleMarker(
                [28.6143252, 77.232206],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_8e4fdd4776189a862e4e099ff710f952 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_ae026d5fefe2ce24813059efb59710fb = $(`&lt;div id=&quot;html_ae026d5fefe2ce24813059efb59710fb&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Tilak Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_8e4fdd4776189a862e4e099ff710f952.setContent(html_ae026d5fefe2ce24813059efb59710fb);



        circle_marker_676c5302059a896d7e7f98bb6ec35add.bindPopup(popup_8e4fdd4776189a862e4e099ff710f952)
        ;




            var circle_marker_c9b598652c82212bf9f08fd43a43537b = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_cabcdc368b85e98861084b60ac6f53d1 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_4249bd99701d2318be94c11616ffabf4 = $(`&lt;div id=&quot;html_4249bd99701d2318be94c11616ffabf4&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Tyag Raj Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_cabcdc368b85e98861084b60ac6f53d1.setContent(html_4249bd99701d2318be94c11616ffabf4);



        circle_marker_c9b598652c82212bf9f08fd43a43537b.bindPopup(popup_cabcdc368b85e98861084b60ac6f53d1)
        ;




            var circle_marker_218ee386da2809963b37d0ed540f0565 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_6262740196df18dc44b92b7b2781d2e0 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_3d76e13199f80e12856b81bb6191bc9d = $(`&lt;div id=&quot;html_3d76e13199f80e12856b81bb6191bc9d&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Vandemataram Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_6262740196df18dc44b92b7b2781d2e0.setContent(html_3d76e13199f80e12856b81bb6191bc9d);



        circle_marker_218ee386da2809963b37d0ed540f0565.bindPopup(popup_6262740196df18dc44b92b7b2781d2e0)
        ;




            var circle_marker_34294421b1251b678abedbb4b030a9e2 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_d59bc7533f5684eb1545f9e33ecd9905 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_a9be82c229aa67eac3e64a2817e7a752 = $(`&lt;div id=&quot;html_a9be82c229aa67eac3e64a2817e7a752&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Vandemataram Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_d59bc7533f5684eb1545f9e33ecd9905.setContent(html_a9be82c229aa67eac3e64a2817e7a752);



        circle_marker_34294421b1251b678abedbb4b030a9e2.bindPopup(popup_d59bc7533f5684eb1545f9e33ecd9905)
        ;




            var circle_marker_a1d0a6d7625a37958db07a38ed5f6f26 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_76b6800ac23dbf4be4f834ce15010f8a = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_0ec13f90952585d4d062a273b6564de0 = $(`&lt;div id=&quot;html_0ec13f90952585d4d062a273b6564de0&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Veer Banda Bairagi Marg&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_76b6800ac23dbf4be4f834ce15010f8a.setContent(html_0ec13f90952585d4d062a273b6564de0);



        circle_marker_a1d0a6d7625a37958db07a38ed5f6f26.bindPopup(popup_76b6800ac23dbf4be4f834ce15010f8a)
        ;




            var circle_marker_601507d32e2a125d5851d3815e1c54e6 = L.circleMarker(
                [28.6311014, 77.2785104],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_2a4d7fc48a9a25350ac542b499a278bd = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_8ac2590dc90b4d8fc7cdd85e03ee00ab = $(`&lt;div id=&quot;html_8ac2590dc90b4d8fc7cdd85e03ee00ab&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Vikas Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_2a4d7fc48a9a25350ac542b499a278bd.setContent(html_8ac2590dc90b4d8fc7cdd85e03ee00ab);



        circle_marker_601507d32e2a125d5851d3815e1c54e6.bindPopup(popup_2a4d7fc48a9a25350ac542b499a278bd)
        ;




            var circle_marker_da1ea153d87549198c7c24c2fcafa1aa = L.circleMarker(
                [28.7039546, 77.2589452],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_b83bbe8e229179f069713db5ffd01a4c = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_f3327240c4d6722db75ce6a35bbff57c = $(`&lt;div id=&quot;html_f3327240c4d6722db75ce6a35bbff57c&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Wazirabad Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_b83bbe8e229179f069713db5ffd01a4c.setContent(html_f3327240c4d6722db75ce6a35bbff57c);



        circle_marker_da1ea153d87549198c7c24c2fcafa1aa.bindPopup(popup_b83bbe8e229179f069713db5ffd01a4c)
        ;




            var circle_marker_5fade84cf1ab93da90c389b396f8da69 = L.circleMarker(
                [28.7039546, 77.2589452],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_67d25a5a3e58357093c5dba3372226c6 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_267ad65cae021fb25a3e1fcd7d94fc2f = $(`&lt;div id=&quot;html_267ad65cae021fb25a3e1fcd7d94fc2f&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Wazirabad Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_67d25a5a3e58357093c5dba3372226c6.setContent(html_267ad65cae021fb25a3e1fcd7d94fc2f);



        circle_marker_5fade84cf1ab93da90c389b396f8da69.bindPopup(popup_67d25a5a3e58357093c5dba3372226c6)
        ;




            var circle_marker_730fb76f17d474fc6ea9ece72bbcd798 = L.circleMarker(
                [28.7039546, 77.2589452],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_55c5f30b7749e3d67bfd2a1300f492df = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_b030b0378cb1c976a050142c6b7f475d = $(`&lt;div id=&quot;html_b030b0378cb1c976a050142c6b7f475d&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Wazirabad Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_55c5f30b7749e3d67bfd2a1300f492df.setContent(html_b030b0378cb1c976a050142c6b7f475d);



        circle_marker_730fb76f17d474fc6ea9ece72bbcd798.bindPopup(popup_55c5f30b7749e3d67bfd2a1300f492df)
        ;




            var circle_marker_c8e43a1e7beacbc302d5f78f154f536c = L.circleMarker(
                [28.7039546, 77.2589452],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;red&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;red&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_ccb59732c36826baa80c0329ddea1916 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_7c37cbbc8b588bbad62572aed353ce29 = $(`&lt;div id=&quot;html_7c37cbbc8b588bbad62572aed353ce29&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Wazirabad Road&lt;br&gt;         Risk: High&lt;/div&gt;`)[0];
                popup_ccb59732c36826baa80c0329ddea1916.setContent(html_7c37cbbc8b588bbad62572aed353ce29);



        circle_marker_c8e43a1e7beacbc302d5f78f154f536c.bindPopup(popup_ccb59732c36826baa80c0329ddea1916)
        ;




            var circle_marker_b955d197310571839da1b93b3e8e1235 = L.circleMarker(
                [28.7039546, 77.2589452],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_12b69cec8c802e69de1e5be539ae9593 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_78ce8763976536c6dd1b1243a6f47aa2 = $(`&lt;div id=&quot;html_78ce8763976536c6dd1b1243a6f47aa2&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Wazirabad Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_12b69cec8c802e69de1e5be539ae9593.setContent(html_78ce8763976536c6dd1b1243a6f47aa2);



        circle_marker_b955d197310571839da1b93b3e8e1235.bindPopup(popup_12b69cec8c802e69de1e5be539ae9593)
        ;




            var circle_marker_b6b0c73e0d2ae03d9286f09ef6ef5746 = L.circleMarker(
                [28.7039546, 77.2589452],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_aafe92bab34e3e83b6ebdaeb959822e0 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_7c0e8d09be028557efb2d0bce03ed1e2 = $(`&lt;div id=&quot;html_7c0e8d09be028557efb2d0bce03ed1e2&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Wazirabad Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_aafe92bab34e3e83b6ebdaeb959822e0.setContent(html_7c0e8d09be028557efb2d0bce03ed1e2);



        circle_marker_b6b0c73e0d2ae03d9286f09ef6ef5746.bindPopup(popup_aafe92bab34e3e83b6ebdaeb959822e0)
        ;




            var circle_marker_4ee3e06536f0ab5e0a2cd3e27efe6852 = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_d79c36e1476f5439d7d5805a0f6e0b68 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_7637f77498f3ef15c1eb27ed87740b31 = $(`&lt;div id=&quot;html_7637f77498f3ef15c1eb27ed87740b31&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: DAVP Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_d79c36e1476f5439d7d5805a0f6e0b68.setContent(html_7637f77498f3ef15c1eb27ed87740b31);



        circle_marker_4ee3e06536f0ab5e0a2cd3e27efe6852.bindPopup(popup_d79c36e1476f5439d7d5805a0f6e0b68)
        ;




            var circle_marker_300d1a94c1a342871aa13f603439bf55 = L.circleMarker(
                [28.5529995, 77.2453159],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_9d7524811f448c09f705c6954bb3c6eb = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_77d452f71058c7616f9e5b0807c8efd2 = $(`&lt;div id=&quot;html_77d452f71058c7616f9e5b0807c8efd2&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Lala Lajpat Rai Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_9d7524811f448c09f705c6954bb3c6eb.setContent(html_77d452f71058c7616f9e5b0807c8efd2);



        circle_marker_300d1a94c1a342871aa13f603439bf55.bindPopup(popup_9d7524811f448c09f705c6954bb3c6eb)
        ;




            var circle_marker_86fe555357d393d25128bc51dba37957 = L.circleMarker(
                [28.5529995, 77.2453159],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_e9586a8b05e0dcef4f907865a70b6c1e = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_15e42382519905eae21c0fc7f4cc35ee = $(`&lt;div id=&quot;html_15e42382519905eae21c0fc7f4cc35ee&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Lala Lajpat Rai Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_e9586a8b05e0dcef4f907865a70b6c1e.setContent(html_15e42382519905eae21c0fc7f4cc35ee);



        circle_marker_86fe555357d393d25128bc51dba37957.bindPopup(popup_e9586a8b05e0dcef4f907865a70b6c1e)
        ;




            var circle_marker_0f5e0484780c60722eff052705bbbbba = L.circleMarker(
                [28.5695012, 77.1229403],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_08861d4c7a86f50661cf8c3dd5577a59 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_f9b487f1b9503c08af13978b1e9f8053 = $(`&lt;div id=&quot;html_f9b487f1b9503c08af13978b1e9f8053&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Palam Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_08861d4c7a86f50661cf8c3dd5577a59.setContent(html_f9b487f1b9503c08af13978b1e9f8053);



        circle_marker_0f5e0484780c60722eff052705bbbbba.bindPopup(popup_08861d4c7a86f50661cf8c3dd5577a59)
        ;




            var circle_marker_8670feec192060cfcaa350e8c2378b13 = L.circleMarker(
                [28.6138954, 77.2090057],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_5cdeb916588b9685956b011b5357e028 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_ae0501a9bc98dbd87b42f0da7df91efc = $(`&lt;div id=&quot;html_ae0501a9bc98dbd87b42f0da7df91efc&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: --&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_5cdeb916588b9685956b011b5357e028.setContent(html_ae0501a9bc98dbd87b42f0da7df91efc);



        circle_marker_8670feec192060cfcaa350e8c2378b13.bindPopup(popup_5cdeb916588b9685956b011b5357e028)
        ;




            var circle_marker_1da813cee66ef12e50589ab78609368f = L.circleMarker(
                [28.4785201, 77.0739833],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_eadda742cc54ad8be3ec0795fbb39969 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_d2a22291792765d06222161144359b97 = $(`&lt;div id=&quot;html_d2a22291792765d06222161144359b97&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: NH-48 Gurugram Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_eadda742cc54ad8be3ec0795fbb39969.setContent(html_d2a22291792765d06222161144359b97);



        circle_marker_1da813cee66ef12e50589ab78609368f.bindPopup(popup_eadda742cc54ad8be3ec0795fbb39969)
        ;




            var circle_marker_b4f8b3ebdaba359d40534a91ca54749f = L.circleMarker(
                [28.6138954, 77.2090057],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_ea07d4ea3a78f135954b3e0598cf5c51 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_8d75454f00aa8e44ff29cb26fd37e6b1 = $(`&lt;div id=&quot;html_8d75454f00aa8e44ff29cb26fd37e6b1&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: --&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_ea07d4ea3a78f135954b3e0598cf5c51.setContent(html_8d75454f00aa8e44ff29cb26fd37e6b1);



        circle_marker_b4f8b3ebdaba359d40534a91ca54749f.bindPopup(popup_ea07d4ea3a78f135954b3e0598cf5c51)
        ;




            var circle_marker_02530aef35decf2473ad6e0cf8295fad = L.circleMarker(
                [28.6138954, 77.2090057],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_485daec2bdc16eecbe3ade596dce6524 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_ffab757577c6d702de39b0685f1b306c = $(`&lt;div id=&quot;html_ffab757577c6d702de39b0685f1b306c&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: --&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_485daec2bdc16eecbe3ade596dce6524.setContent(html_ffab757577c6d702de39b0685f1b306c);



        circle_marker_02530aef35decf2473ad6e0cf8295fad.bindPopup(popup_485daec2bdc16eecbe3ade596dce6524)
        ;




            var circle_marker_50f7e915d9856138385c408401e9669b = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_ffece430839e479594fa84636feb145c = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_8e3f79b2b1a946cdc1b555dda0f246a2 = $(`&lt;div id=&quot;html_8e3f79b2b1a946cdc1b555dda0f246a2&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: J.B. Tito Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_ffece430839e479594fa84636feb145c.setContent(html_8e3f79b2b1a946cdc1b555dda0f246a2);



        circle_marker_50f7e915d9856138385c408401e9669b.bindPopup(popup_ffece430839e479594fa84636feb145c)
        ;




            var circle_marker_d367be1489335cde534e473a0d23e6ce = L.circleMarker(
                [28.6760412, 77.2941767],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_904cd04ec562000984375ad6c0844cc1 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_78d7295974897e44952b826df86f940b = $(`&lt;div id=&quot;html_78d7295974897e44952b826df86f940b&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: GT Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_904cd04ec562000984375ad6c0844cc1.setContent(html_78d7295974897e44952b826df86f940b);



        circle_marker_d367be1489335cde534e473a0d23e6ce.bindPopup(popup_904cd04ec562000984375ad6c0844cc1)
        ;




            var circle_marker_96a4245231f8bffd461a9d6224756b6c = L.circleMarker(
                [28.431137242675153, 77.29961384904458],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_d7be33b8b589eb038b8e78f361253a6c = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_783a5b47a291c2fff6bf03372c6c6526 = $(`&lt;div id=&quot;html_783a5b47a291c2fff6bf03372c6c6526&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: Jhilmil Industrial Area, Railway Road&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_d7be33b8b589eb038b8e78f361253a6c.setContent(html_783a5b47a291c2fff6bf03372c6c6526);



        circle_marker_96a4245231f8bffd461a9d6224756b6c.bindPopup(popup_d7be33b8b589eb038b8e78f361253a6c)
        ;




            var circle_marker_f7f6622a1177dad928c57b64a1c32888 = L.circleMarker(
                [28.6138954, 77.2090057],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_8792a20035a1387437f32ebbdd375a80 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_4b9f05f172a8cc9063aaffdeed6e6429 = $(`&lt;div id=&quot;html_4b9f05f172a8cc9063aaffdeed6e6429&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: --&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_8792a20035a1387437f32ebbdd375a80.setContent(html_4b9f05f172a8cc9063aaffdeed6e6429);



        circle_marker_f7f6622a1177dad928c57b64a1c32888.bindPopup(popup_8792a20035a1387437f32ebbdd375a80)
        ;




            var circle_marker_7cd4423b033a121490b8e5103155a04f = L.circleMarker(
                [28.6138954, 77.2090057],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_0120061490fe20cffe5c17680f4229d8 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_0b57f57c713dd9841c0bceddaa2e44ef = $(`&lt;div id=&quot;html_0b57f57c713dd9841c0bceddaa2e44ef&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: --&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_0120061490fe20cffe5c17680f4229d8.setContent(html_0b57f57c713dd9841c0bceddaa2e44ef);



        circle_marker_7cd4423b033a121490b8e5103155a04f.bindPopup(popup_0120061490fe20cffe5c17680f4229d8)
        ;




            var circle_marker_73817212e352bd0bd57bb82d5dee2fc1 = L.circleMarker(
                [28.6138954, 77.2090057],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_527ebd2c3337063701c00fbaa4f543fc = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_b9922aab92ccb4ea5cc91e7c4c83b586 = $(`&lt;div id=&quot;html_b9922aab92ccb4ea5cc91e7c4c83b586&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: --&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_527ebd2c3337063701c00fbaa4f543fc.setContent(html_b9922aab92ccb4ea5cc91e7c4c83b586);



        circle_marker_73817212e352bd0bd57bb82d5dee2fc1.bindPopup(popup_527ebd2c3337063701c00fbaa4f543fc)
        ;




            var circle_marker_38bfaf61b18a8444aa2cd85b09a72da8 = L.circleMarker(
                [28.4638104, 77.1862889],
                {&quot;bubblingMouseEvents&quot;: true, &quot;color&quot;: &quot;orange&quot;, &quot;dashArray&quot;: null, &quot;dashOffset&quot;: null, &quot;fill&quot;: true, &quot;fillColor&quot;: &quot;orange&quot;, &quot;fillOpacity&quot;: 0.2, &quot;fillRule&quot;: &quot;evenodd&quot;, &quot;lineCap&quot;: &quot;round&quot;, &quot;lineJoin&quot;: &quot;round&quot;, &quot;opacity&quot;: 1.0, &quot;radius&quot;: 6, &quot;stroke&quot;: true, &quot;weight&quot;: 3}
            ).addTo(map_85b6dae56b65c032c36f2ae47006acab);


        var popup_319f2e58a2b691992a86f30c75bab9f8 = L.popup({
  &quot;maxWidth&quot;: &quot;100%&quot;,
});



                var html_576bec914968bc15c04dd10992c42b54 = $(`&lt;div id=&quot;html_576bec914968bc15c04dd10992c42b54&quot; style=&quot;width: 100.0%; height: 100.0%;&quot;&gt;         Road: SSN Marg&lt;br&gt;         Risk: Medium&lt;/div&gt;`)[0];
                popup_319f2e58a2b691992a86f30c75bab9f8.setContent(html_576bec914968bc15c04dd10992c42b54);



        circle_marker_38bfaf61b18a8444aa2cd85b09a72da8.bindPopup(popup_319f2e58a2b691992a86f30c75bab9f8)
        ;



&lt;/script&gt;
&lt;/html&gt;" style="position:absolute;width:100%;height:100%;left:0;top:0;border:none !important;" allowfullscreen webkitallowfullscreen mozallowfullscreen></iframe></div></div>




```python
from folium.plugins import HeatMap

m = folium.Map(location=[28.61, 77.23], zoom_start=11)

heat_data = delhi[["Latitude", "Longitude", "Frequency"]].values.tolist()

HeatMap(heat_data).add_to(m)

m

```




<div style="width:100%;"><div style="position:relative;width:100%;height:0;padding-bottom:60%;"><span style="color:#565656">Make this Notebook Trusted to load map: File -> Trust Notebook</span><iframe srcdoc="&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;

    &lt;meta http-equiv=&quot;content-type&quot; content=&quot;text/html; charset=UTF-8&quot; /&gt;
    &lt;script src=&quot;https://cdn.jsdelivr.net/npm/leaflet@1.9.3/dist/leaflet.js&quot;&gt;&lt;/script&gt;
    &lt;script src=&quot;https://code.jquery.com/jquery-3.7.1.min.js&quot;&gt;&lt;/script&gt;
    &lt;script src=&quot;https://cdn.jsdelivr.net/npm/bootstrap@5.2.2/dist/js/bootstrap.bundle.min.js&quot;&gt;&lt;/script&gt;
    &lt;script src=&quot;https://cdnjs.cloudflare.com/ajax/libs/Leaflet.awesome-markers/2.0.2/leaflet.awesome-markers.js&quot;&gt;&lt;/script&gt;
    &lt;link rel=&quot;stylesheet&quot; href=&quot;https://cdn.jsdelivr.net/npm/leaflet@1.9.3/dist/leaflet.css&quot;/&gt;
    &lt;link rel=&quot;stylesheet&quot; href=&quot;https://cdn.jsdelivr.net/npm/bootstrap@5.2.2/dist/css/bootstrap.min.css&quot;/&gt;
    &lt;link rel=&quot;stylesheet&quot; href=&quot;https://netdna.bootstrapcdn.com/bootstrap/3.0.0/css/bootstrap-glyphicons.css&quot;/&gt;
    &lt;link rel=&quot;stylesheet&quot; href=&quot;https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.2.0/css/all.min.css&quot;/&gt;
    &lt;link rel=&quot;stylesheet&quot; href=&quot;https://cdnjs.cloudflare.com/ajax/libs/Leaflet.awesome-markers/2.0.2/leaflet.awesome-markers.css&quot;/&gt;
    &lt;link rel=&quot;stylesheet&quot; href=&quot;https://cdn.jsdelivr.net/gh/python-visualization/folium/folium/templates/leaflet.awesome.rotate.min.css&quot;/&gt;

            &lt;meta name=&quot;viewport&quot; content=&quot;width=device-width,
                initial-scale=1.0, maximum-scale=1.0, user-scalable=no&quot; /&gt;
            &lt;style&gt;
                #map_494727e9e97051ec2c87c57ce8b1839b {
                    position: relative;
                    width: 100.0%;
                    height: 100.0%;
                    left: 0.0%;
                    top: 0.0%;
                }
                .leaflet-container { font-size: 1rem; }
            &lt;/style&gt;

            &lt;style&gt;html, body {
                width: 100%;
                height: 100%;
                margin: 0;
                padding: 0;
            }
            &lt;/style&gt;

            &lt;style&gt;#map {
                position:absolute;
                top:0;
                bottom:0;
                right:0;
                left:0;
                }
            &lt;/style&gt;

            &lt;script&gt;
                L_NO_TOUCH = false;
                L_DISABLE_3D = false;
            &lt;/script&gt;


    &lt;script src=&quot;https://cdn.jsdelivr.net/gh/python-visualization/folium@main/folium/templates/leaflet_heat.min.js&quot;&gt;&lt;/script&gt;
&lt;/head&gt;
&lt;body&gt;


            &lt;div class=&quot;folium-map&quot; id=&quot;map_494727e9e97051ec2c87c57ce8b1839b&quot; &gt;&lt;/div&gt;

&lt;/body&gt;
&lt;script&gt;


            var map_494727e9e97051ec2c87c57ce8b1839b = L.map(
                &quot;map_494727e9e97051ec2c87c57ce8b1839b&quot;,
                {
                    center: [28.61, 77.23],
                    crs: L.CRS.EPSG3857,
                    ...{
  &quot;zoom&quot;: 11,
  &quot;zoomControl&quot;: true,
  &quot;preferCanvas&quot;: false,
}

                }
            );





            var tile_layer_dd64a30485199b695f0c80ae9cdd4075 = L.tileLayer(
                &quot;https://tile.openstreetmap.org/{z}/{x}/{y}.png&quot;,
                {
  &quot;minZoom&quot;: 0,
  &quot;maxZoom&quot;: 19,
  &quot;maxNativeZoom&quot;: 19,
  &quot;noWrap&quot;: false,
  &quot;attribution&quot;: &quot;\u0026copy; \u003ca href=\&quot;https://www.openstreetmap.org/copyright\&quot;\u003eOpenStreetMap\u003c/a\u003e contributors&quot;,
  &quot;subdomains&quot;: &quot;abc&quot;,
  &quot;detectRetina&quot;: false,
  &quot;tms&quot;: false,
  &quot;opacity&quot;: 1,
}

            );


            tile_layer_dd64a30485199b695f0c80ae9cdd4075.addTo(map_494727e9e97051ec2c87c57ce8b1839b);


            var heat_map_434bc1f45837b6e077b76ceeb35847bf = L.heatLayer(
                [[28.431137242675153, 77.29961384904458, 1.0], [28.6107539, 77.2263128, 1.0], [28.5275279, 77.1893998, 1.0], [28.5275279, 77.1893998, 1.0], [28.6843649, 77.16634, 1.0], [28.6251246, 77.2097432, 1.0], [28.6251246, 77.2097432, 1.0], [28.6251246, 77.2097432, 1.0], [28.6120711, 77.0325062, 1.0], [28.5805029, 77.211666, 1.0], [28.5805029, 77.211666, 2.0], [28.5805029, 77.211666, 3.0], [28.5805029, 77.211666, 1.0], [28.5913801, 77.2128294, 4.0], [28.5913801, 77.2128294, 1.0], [28.5913801, 77.2128294, 1.0], [28.5805029, 77.211666, 1.0], [28.7048332, 77.2115558, 1.0], [28.7765755, 77.0461752, 1.0], [28.6119146, 77.2468372, 1.0], [28.6677844, 77.2126945, 1.0], [28.6677844, 77.2126945, 2.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 2.0], [28.6149602, 77.0834121, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 2.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 3.0], [28.5954011, 77.0738061, 5.0], [28.5954011, 77.0738061, 1.0], [28.5954011, 77.0738061, 1.0], [28.5954011, 77.0738061, 1.0], [28.6387617, 77.1431242, 1.0], [28.431137242675153, 77.29961384904458, 5.0], [28.431137242675153, 77.29961384904458, 2.0], [28.431137242675153, 77.29961384904458, 5.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 4.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 2.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.6671335, 77.2166137, 2.0], [28.431137242675153, 77.29961384904458, 1.0], [28.7972131, 77.0304395, 1.0], [28.7008243, 77.0925141, 1.0], [28.6003404, 77.1967367, 2.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.3382343, 77.3160567, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.5529995, 77.2453159, 1.0], [28.5529995, 77.2453159, 1.0], [28.5529995, 77.2453159, 1.0], [28.5529995, 77.2453159, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.5923949, 77.2366541, 1.0], [28.5054709, 77.2764802, 2.0], [28.5054709, 77.2764802, 3.0], [28.5054709, 77.2764802, 1.0], [28.5054709, 77.2764802, 1.0], [28.5054709, 77.2764802, 1.0], [28.5054709, 77.2764802, 7.0], [28.5054709, 77.2764802, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.5473735, 77.1253446, 1.0], [28.6068133, 77.2243737, 1.0], [28.5070893, 77.3000619, 1.0], [28.5070893, 77.3000619, 2.0], [28.5070893, 77.3000619, 1.0], [28.5070893, 77.3000619, 1.0], [28.5070893, 77.3000619, 2.0], [28.6101186, 77.2213509, 1.0], [28.6334521, 77.2266682, 1.0], [16.7770917, 96.1556933, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.6636007, 76.9446751, 1.0], [28.5354329, 77.0445902, 1.0], [28.5354329, 77.0445902, 1.0], [28.5354329, 77.0445902, 1.0], [28.5354599, 77.0443968, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.6129456, 77.3008496, 1.0], [28.6129456, 77.3008496, 1.0], [28.6129456, 77.3008496, 1.0], [28.6129456, 77.3008496, 5.0], [28.6436083, 77.0210542, 1.0], [28.6436083, 77.0210542, 5.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 3.0], [28.6983598, 77.3105903, 1.0], [28.6981652, 77.0608013, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.669713, 77.1673574, 1.0], [28.5492511, 77.186917, 1.0], [28.5492511, 77.186917, 1.0], [28.5492511, 77.186917, 1.0], [28.5492511, 77.186917, 1.0], [28.5492511, 77.186917, 1.0], [28.5492511, 77.186917, 3.0], [28.6056309, 77.1172974, 1.0], [28.6445708, 77.1698434, 1.0], [28.6445708, 77.1698434, 1.0], [28.6441243, 77.1902318, 1.0], [28.6219572, 77.2132402, 1.0], [28.6219572, 77.2132402, 1.0], [28.6219572, 77.2132402, 1.0], [28.6175047, 77.2134895, 1.0], [28.6175047, 77.2134895, 1.0], [28.6175047, 77.2134895, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.6281165, 77.1760868, 1.0], [28.6536636, 77.2044605, 2.0], [28.6245376, 77.1351034, 1.0], [28.6245376, 77.1351034, 2.0], [28.6245376, 77.1351034, 1.0], [28.6245376, 77.1351034, 2.0], [28.6245376, 77.1351034, 2.0], [28.6245376, 77.1351034, 1.0], [28.6245376, 77.1351034, 5.0], [28.6245376, 77.1351034, 2.0], [28.6245376, 77.1351034, 1.0], [28.6245376, 77.1351034, 1.0], [28.6245376, 77.1351034, 1.0], [28.6245376, 77.1351034, 1.0], [28.6245376, 77.1351034, 1.0], [28.6245376, 77.1351034, 1.0], [28.6245376, 77.1351034, 1.0], [28.6245376, 77.1351034, 2.0], [28.431137242675153, 77.29961384904458, 1.0], [28.6245376, 77.1351034, 2.0], [28.6245376, 77.1351034, 1.0], [28.6245376, 77.1351034, 1.0], [28.6245376, 77.1351034, 1.0], [28.6245376, 77.1351034, 1.0], [28.5966032, 77.0667811, 1.0], [12.911164, 77.6264504, 2.0], [28.6822878, 77.0443619, 2.0], [28.6822878, 77.0443619, 1.0], [28.6822878, 77.0443619, 1.0], [28.6822878, 77.0443619, 2.0], [28.6822878, 77.0443619, 1.0], [28.6822878, 77.0443619, 1.0], [28.6822878, 77.0443619, 1.0], [28.6822878, 77.0443619, 1.0], [28.6822878, 77.0443619, 7.0], [28.6822878, 77.0443619, 2.0], [28.6822878, 77.0443619, 1.0], [28.6822878, 77.0443619, 1.0], [28.6195468, 77.209863, 1.0], [28.6024772, 77.1827751, 1.0], [28.6024772, 77.1827751, 1.0], [28.6122442, 77.1043456, 1.0], [28.6113508, 77.2299887, 1.0], [28.6265751, 77.19522, 1.0], [28.609335, 77.2396558, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 3.0], [28.5844558, 77.2248024, 1.0], [28.4638104, 77.1862889, 2.0], [28.4638104, 77.1862889, 1.0], [28.4638104, 77.1862889, 6.0], [28.6074306, 77.2121723, 1.0], [28.5643571, 77.1785418, 1.0], [28.5909181, 77.1291103, 1.0], [28.6143252, 77.232206, 1.0], [28.6143252, 77.232206, 1.0], [28.6143252, 77.232206, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.431137242675153, 77.29961384904458, 5.0], [28.6311014, 77.2785104, 2.0], [28.7039546, 77.2589452, 1.0], [28.7039546, 77.2589452, 1.0], [28.7039546, 77.2589452, 1.0], [28.7039546, 77.2589452, 3.0], [28.7039546, 77.2589452, 1.0], [28.7039546, 77.2589452, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.5529995, 77.2453159, 1.0], [28.5529995, 77.2453159, 1.0], [28.5695012, 77.1229403, 1.0], [28.6138954, 77.2090057, 1.0], [28.4785201, 77.0739833, 1.0], [28.6138954, 77.2090057, 1.0], [28.6138954, 77.2090057, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.6760412, 77.2941767, 1.0], [28.431137242675153, 77.29961384904458, 1.0], [28.6138954, 77.2090057, 1.0], [28.6138954, 77.2090057, 1.0], [28.6138954, 77.2090057, 1.0], [28.4638104, 77.1862889, 1.0]],
                {
  &quot;minOpacity&quot;: 0.5,
  &quot;maxZoom&quot;: 18,
  &quot;radius&quot;: 25,
  &quot;blur&quot;: 15,
}
            );


            heat_map_434bc1f45837b6e077b76ceeb35847bf.addTo(map_494727e9e97051ec2c87c57ce8b1839b);

&lt;/script&gt;
&lt;/html&gt;" style="position:absolute;width:100%;height:100%;left:0;top:0;border:none !important;" allowfullscreen webkitallowfullscreen mozallowfullscreen></iframe></div></div>




```python

```
