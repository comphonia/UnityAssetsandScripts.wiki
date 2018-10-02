    <?php
		$filename = "textFile.txt";
		$lbValue = "";

		if(isset($_POST)){
			if(isset($_POST["saveleaderboard"])){
				$lbValue= $_POST["text"];
				$myfile = fopen($filename, "w") or die("Unable to open file!");
				fwrite($myfile, $lbValue);
				fclose($myfile);
				echo $lbValue;	
			}
			else if(isset($_POST["loadleaderboard"])){
				if (file_exists($filename)){
					$myfile = fopen($filename, "r") or die("Unable to open file!");
					echo fread($myfile,filesize($filename));
					fclose($myfile);
				}
			}
		}
		?>
	