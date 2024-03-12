Welcome to the WAO_WeatherSafety wiki!

The **WAO** (_Weizmann Astrophysical Observatory_) at Neot Smadar in the Southern Negev desert has various environmental data sources (weather stations, etc.) that contribute to a centralized _**safe/unsafe**_ value at any given time.

This project implements a server that:
* Gathers data from a number of stations
* Records the data to a database for posterity
* Digests the data into a list of sensors that ultimately provide the _**safe/unsafe**_ value
* Serves HTTP API queries for getting the _**safe/unsafe**_ value