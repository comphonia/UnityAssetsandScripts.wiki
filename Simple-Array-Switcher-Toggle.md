using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class UIControl : MonoBehaviour
{
    private int counter = 0;
    public GameObject[] piece;

    public void Next()  // Called by Next Button
    {

        if (counter < piece.Length - 1)
        {
            counter++;
            piece[counter].SetActive(true);
            piece[counter - 1].SetActive(false);
        }
        else
        {
            piece[counter].SetActive(false);
            counter = 0;
            piece[counter].SetActive(true);

        }
    }

    public void Prev() // Called by Previous Button
    {
        if (counter > 0)
        {
            counter--;
            piece[counter].SetActive(true);
            piece[counter + 1].SetActive(false);
        }
        else
        {
            piece[counter].SetActive(false);
            counter = piece.Length - 1;
            piece[counter].SetActive(true);

        }
    }

}
