Data Generation
Since the actual metadata.csv file was not available, the application generates sample data that mimics the structure of the CORD-19 dataset, including:

Paper titles with COVID-19 related terms

Abstracts with realistic content

Publication dates (mostly between 2019-2022)

Journal names from prominent scientific publications

Source information

Data Cleaning Process
The implementation demonstrates:

Handling missing values in journal names

Converting publish_time to datetime format

Extracting year from publication dates

Creating new features like abstract word count

Cleaning and standardizing journal names

Visualizations
The application includes multiple visualizations:

Bar charts showing publications by year

Horizontal bar charts of top journals

Word clouds of paper titles

Pie charts of source distributions

Interactive Features
Users can:

Filter data by year range using a slider

View updated visualizations based on filters

Explore sample data from filtered results

Challenges and Solutions
Missing Dataset: Created realistic sample data to demonstrate the analysis workflow

Date Processing: Implemented robust datetime conversion with error handling

Missing Values: Developed strategies for handling missing journal names

Visualization: Created informative charts that would work with both sample and real data

Learning Outcomes
This project provided practical experience with:

Data loading and exploration with pandas

Data cleaning and preprocessing techniques

Creating visualizations with matplotlib and seaborn

Building interactive web applications with Streamlit

Handling real-world data challenges like missing values

Documenting and presenting data analysis projects

Future Improvements
With access to the actual CORD-19 dataset, the application could be enhanced with:

Analysis of actual research paper content

Topic modeling of COVID-19 research trends

Author network analysis

Citation analysis

Integration with NLP techniques for deeper insights

Author
derick maloba
derickmaloba19@gmail.com

License
This project is for educational purposes as part of a coursework assignment.


