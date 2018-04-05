    public List<int> intList = new List<int>();
    int i;
    void Start () {
        //Loop adds numbers 1 - 5
        for (int i = 0; i < 6; i++)
        {
            intList.Add(i);
        }
        
    }
	
	public void onClick()
    {
       int j = Random.Range(0, intList.Count); // Gets a random value
        i = intList[j]; //sets i to rnd value in int list
        intList.Remove(intList[j]); // remove that random value
        print(i); 
    }