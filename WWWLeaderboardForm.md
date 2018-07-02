using System;
using System.Collections;
using UnityEngine;
using UnityEngine.Networking;

public class WWWFormLeaderboard
{


    string leaderboard_url = "https://yoururl.php";

    private static LeaderboardManager lbManager;

    /// <summary>
    /// METHOD: saves leaderboard data to server
    /// </summary>
    /// <param name="leaderboardList"></param>
    /// <returns></returns>
    public IEnumerator SaveLeaderboard(Leaderboard[] leaderboardList)
    {
        WWWForm form = new WWWForm();

        // This block breaks up our array values and passes them to the server as a single string
        // you can you json or any other method in saving files to a server but unity form only accepts string so I had to be creative
        {
            string leaderboard = "";
            for (int i = 0; i < leaderboardList.Length; i++)
            {

                if (leaderboardList[i].playerName != null && leaderboardList[i].playerName != "")
                {
                    leaderboard += leaderboardList[i].playerName.Trim() + ",";
                    if (i == leaderboardList.Length - 1)
                    {
                        leaderboard += leaderboardList[i].playerScore.ToString();
                    }
                    else leaderboard += leaderboardList[i].playerScore.ToString() + ",";
                }
            }
        }
        form.AddField("leaderboard", leaderboard);

        var download = UnityWebRequest.Post(leaderboard_url, form);
        yield return download.SendWebRequest();

        if (download.isNetworkError || download.isHttpError)
        {
            Debug.Log("Error downloading: " + download.error);
        }
        else
        {
            // show the highscores
            Debug.Log(download.downloadHandler.text);
        }
    }

    public IEnumerator LoadLeaderboard()
    {
        WWWForm form = new WWWForm();
        form.AddField("loadleaderboard", "true");

        var download = UnityWebRequest.Post(leaderboard_url, form);
        yield return download.SendWebRequest();

        if (download.isNetworkError || download.isHttpError)
        {
            Debug.Log("Error downloading: " + download.error);
        }
        else
        {
            // Return received leaderboard
            ScoreManager.leaderboardManager.SetLeaderboard(buildLeaderboard(download.downloadHandler.text));
        }
    }

    private Leaderboard[] buildLeaderboard(string text)
    {
        // Debug
        string[] a = text.Trim().Split(',');
        Leaderboard[] leaderboard = new Leaderboard[7];
        int j = 0;
        int k = 1;
        for (int i = 0; i < leaderboard.Length; i++)
        {
            try
            {
                leaderboard[i] = new Leaderboard(a[j], Convert.ToInt32(a[k]));
            }
            catch (Exception)
            {

                leaderboard[i] = new Leaderboard("", 0);
            }

            j += 2; k += 2;
        }

        return leaderboard;
    }
}

