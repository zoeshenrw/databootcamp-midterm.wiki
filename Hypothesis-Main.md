Welcome to the databootcamp-midterm wiki!

Main Umbrella Theme: How Sports Have Changed Over Time By Earnings

Section: Nationality/Countrys (Nathan): (1) How the diversification of countries have changed over time (2) Which industries have which nationalities and nationality density (3) Which countries are bringing in the percentage of earnings over time
-- NOTE: Zoe has something similar

Section: Earnings Over Time (Zoe) 
1. average earnings (regression) --> increased; valid hypothesis
2. how top-1 players' earnings changed over time (regression) --> increased; valid hypothesis, less valid than the first one
3. growth rate of the top-1 player increase over time --> valid

Section: Individual Sports (Jesse)

Section: Industry and Player Progression (Andy)
1. which industries have higher earnings, and is it significant
2. do individual player's earnings correlate to overall industry trends
3. does being ranked high affect subsequent earnings and how? (This question seems arbitrary, and theoratically dosen't make sense, feel free to suggest something else--Andy)


Data Cleaned: IN 16 ON GITHUB, also PERSON 53(Deion Sanders)--JUST A BASEBALL PLAYER, edit to change

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from plotnine import *
import statsmodels.formula.api as smf
df=pd.read_csv('Forbes Richest Atheletes (Forbes Richest Athletes 1990-2020).csv')
df = df.rename(columns={'earnings ($ million)': 'earnings'})
df = df.rename(columns=lambda x: x.replace(' ', '_'))

df.loc[df['Sport'].str.contains('auto racing', case=False), 'Sport'] = 'NASCAR'
df.loc[df['Sport'].str.contains('f1', case=False), 'Sport'] = 'f1'

df.Sport=df.Sport.str.lower().replace('nba','basketball')

df.columns = df.columns.str.lower()

df.head()