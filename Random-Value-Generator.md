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
//CLASS use by RandomGen rnd = new RandomGen();
// rnd.Generate(10);
public class RandomGen
{
    public List<int> intList = new List<int>();
    /// <summary>
    /// Generates a random unique number from 0 to max [exclusive]
    /// </summary>
    /// <param name="max"></param>
    /// <returns></returns>
    public int Generate(int max)
    {
        while (true)
        {
            //Loop adds numbers
            if (intList.Count == 0)
            {
                for (int i = 0; i < max; i++)
                {
                    intList.Add(i);
                }
            }

            int j = Random.Range(0, intList.Count); // Gets a random value
            int k = intList[j]; //sets k to rnd value in int list
            intList.Remove(intList[j]); // remove that random value from list
            return k;
        }


    }



}