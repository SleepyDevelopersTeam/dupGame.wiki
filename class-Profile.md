# Profile
##Description
This class stores information about player's progress and statistic. At the start of the app, it should load from file number of last opened level, amount of killed enemies, deaths, money and other statistic.After end of each level, it saves all information in file. It is singleton.

## Class members
    static Profile* getInstance();
	int getLastLevel() const;
	void setLastLevel(int number);
	void setMoney(int number);
	int getMoney() const;
	void setNumberKills(int number);
	int getNumberKills() const;
	void setNumberDeaths(int number);
	int getNumberDeaths() const;
	void setName(std::string name);
	std::string getName();
    ...
   