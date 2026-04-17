

---

# Experiment 19: World and Interactive Visualizations

---

### Aim: World and Interactive Visualizations using Python

---

### Theory

Interactive visualization allows users to engage with data by zooming, hovering, and filtering, providing a more immersive experience than static charts. This is particularly useful for geospatial data, where global trends need to be visualized across different countries and regions.

This experiment utilizes **Plotly Express**, a high-level data visualization library that creates interactive, publication-quality figures with minimal code. The focus is on **Choropleth Maps**, which use color-coding to represent values across geographical areas, and interactive **Scatter Plots** that allow for multi-dimensional data exploration through hover effects.



---

### Library and Module Descriptions

The following libraries and specific modules were imported to build the interactive environment:

* **`import plotly.express as px`**: The core library used to create interactive charts, maps, and figures with a simple, high-level syntax.
* **`import pandas as pd`**: Used for managing the datasets and preparing the data frames required for visualization.
* **`from matplotlib_venn import venn2`**: A specialized module used to create two-circle area-weighted Venn diagrams.
---

### Command Descriptions

The following specialized Plotly functions and parameters were used to generate the interactive visualizations:

| Command | One-Line Description |
| :--- | :--- |
| `px.data.gapminder()` | Loads a built-in dataset containing country-level economic and health data over several decades. |
| `px.choropleth()` | Creates an interactive world map where geographical areas are colored based on a specific data variable. |
| `locations='iso_alpha'` | Specifies the column containing the standard three-letter country codes used to map data to the correct geography. |
| `color='gdpPercap'` | Determines which numerical variable will be used to set the color intensity for each country on the map. |
| `hover_name='country'` | Enables an interactive tooltip that displays the name of the country when a user hovers over the map. |
| `projection='natural earth'` | Sets the mathematical method used to project the 3D globe onto a 2D map surface. |
| `px.scatter()` | Generates an interactive scatter plot where individual data points can be inspected by the user. |
| `size='pop'` | Scales the size of the scatter points based on population, creating a "bubble chart" effect. |
| `log_x=True` | Applies a logarithmic scale to the x-axis to better visualize data with a very wide range of values. |
| `fig.show()` | Renders the interactive figure directly within the notebook output cell. |
| `venn2(subsets=(Ab, aB, AB))`|	Creates a two-circle Venn diagram where the size represents the set intersections and differences.|
|`linkage(data, method='ward')`|	Performs hierarchical clustering by calculating the distance between data points using the Ward variance minimization algorithm.|

---

### Functions and Graphs Used

#### 1.Venn2 Diagram
* **Purpose:** To visualize the overlap (intersection) and unique elements between two specific sets of data.
* **Visual Encoding:** The area of each section represents the count of elements, allowing for an immediate visual comparison of set similarity.

#### 2. Interactive Bubble Chart (Scatter Plot)
* **Purpose:** To show the relationship between GDP per capita (Wealth) and Life Expectancy (Health).
* **Visual Encoding:** The size of the bubble represents total population, while the color can be used to distinguish between different continents.

---

### Conclusion

Through this experiment, I successfully implemented world maps and interactive visualizations using Plotly Express. I learned how to utilize ISO country codes for geospatial mapping and how to add interactive layers like hover names and population-based bubble sizing. These interactive tools are essential for modern data storytelling, as they allow the audience to explore complex datasets dynamically rather than viewing a static summary.
