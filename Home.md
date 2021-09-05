Welcome to the Latest-News-Classifier wiki!

https://lakshmipriya-kalapala.github.io/Latest-News-Classifier/

 
#################################################################################################
# 01. DATASET CREATION

# The aim of this script is to create a dataset with the following information:
#   - Name of the article
#   - Content of the article
#   - Category of the article
#################################################################################################

# Installs
# install.packages("readtext", dependencies=T)

# Imports
library(readtext)


# Cleaning environment data
rm(list = ls())

# Working directory
setwd(‘C:\Users\Admin\Downloads\New folder (2)\00. Raw dataset\2019AutonomousVehicleDisengagementReports.xlsx)

# Path definition of the news archives
path <- C:\Users\Admin\Downloads\New folder (2)\00. Raw dataset\2019AutonomousVehicleDisengagementReports.xlsx. Raw dataset/2019/2019-fulltext/reports'

# List with the 5 categories
list_categories <- list.files(path=path)

# Save to dataset the number of files in each category folder
summary_categories <- data.frame(matrix(ncol = 2, nrow = 0))
colnames(summary_categories) <- c('Category', 'Number_of_Files')

for (category in list_categories){
  category_path <- paste(path, category, sep='/')
  n_files <- length(list.files(path=category_path))
  
  summary_categories = rbind(summary_categories, data.frame('Category'=category, 'Number_of_Files'=n_files))
}

summary_categories

# Read every folder and create the final dataframe
df_final <- data.frame(matrix(ncol = 3, nrow = 0))
colnames(df_final) <- c('doc_id', 'text', 'category')

for(category in list_categories){
  category_path <- paste(path, category, sep='/')

  df <- readtext(category_path)
  df["category"] = category
  
  df_final = rbind(df_final, df)
}

colnames(df_final) <- c('File_Name', 'Content', 'Category')

df_final <-
  df_final %>% 
  mutate(Complete_Filename = paste(File_Name, Category, sep='-'))

# Save dataset: .rda
save(df_final, file='Dataset.rda')

# Load dataset
load(file='Dataset.rda')

# Write csv to import to python
write.csv2(df_final,fileEncoding = 'utf8', "News_dataset.csv", row.names = FALSE)

The methodology used to train each model is as follows:

First of all, we'll decide which hyperparameters we want to tune.
Secondly, we'll define the metric we'll get when measuring the performance of a model. In this case, we'll use the accuracy.
We'll perform a Randomized Search Cross Validation process in order to find the hyperparameter region in which we get higher values of accuracy.
Once we find that region, we'll use a Grid Search Cross Validation process to exhaustively find the best combination of hyperparameters.
Once we obtain the best combination of hyperparameters, we'll obtain the accuracy on the training data and the test data, the classification report and the confusion matrix.
Finally, we'll calculate the accuracy of a model with default hyperparameters, to see if we have achieved better results by hyperparameter tuning.

 ![](https://drive.google.![](https://drive.google.com/file/d/1jz_gPk-7ko_vqh6ilBsf4Aq5ggF9lFG_/view?usp=sharing)com/file/d/1cBB-RhSZkNP_lsevkGPizE47qmnhqw8k/view?usp=sharing)
 
 