Welcome to the film-sorter Code:

koden har noter:
tjekker om det er godkendt og mere:






using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Eksamen
{
    class Program
    {
        static void Main(string[] args)
        {
            //string variablen for vores do løkke og switch case erklæres. 
            string tast;

            //do løkken kører de angivne program linjer indtil et defineret krav er mødt.
            do
            {
                //variabler i switchen erklæres.
                string password = " ";
                //tekst udskrives i konsollen, brugeren bedes om et input.
                Console.WriteLine("");
                Console.WriteLine("Tast 1");
                Console.WriteLine("Tast 2");
                Console.WriteLine("Tast 9 for Exit");
                Console.WriteLine("");
                //brugerens input bearbejdes
                tast = Console.ReadLine();
                //switch casen startes, variablen tast indikere hvilken case der skal switches til.
                switch (tast)
                {
                    //Case 1
                    case "1":
                        //variablerne i case 1 erklæres
                        string nr, navn, adresse, postnr, by, email;

                        //tekst udskrives og brugeren bedes om input, inputtet bearbejdes.
                        Console.Write("indtast dit Telefon nr  ");
                        nr = Console.ReadLine();
                        Console.Write("indtast dit fulde Navn  ");
                        navn = Console.ReadLine();
                        Console.Write("indtast din Adress  ");
                        adresse = Console.ReadLine();
                        Console.Write("indtast dit Postnr  ");
                        postnr = Console.ReadLine();
                        Console.Write("indtast din By  ");
                        by = Console.ReadLine();
                        Console.Write("indtast din Email  ");
                        email = Console.ReadLine();

                        //teksten gemmes i et defineret dokument
                        using (System.IO.StreamWriter file =
                            new System.IO.StreamWriter(@"C:\Users\lucas\OneDrive\Skrivebord\prøve.txt", true))
                        {
                            //de angivne variabler ´skrives i dokumentet i 1 enkelt linje.
                            file.Write(nr);
                            //der laves et "," og et mellemrum mellem hver variabel.
                            file.Write(", ");
                            file.Write(navn);
                            file.Write(", ");
                            file.Write(adresse);
                            file.Write(", ");
                            file.Write(postnr);
                            file.Write(", ");
                            file.Write(by);
                            file.Write(", ");
                            file.Write(email);
                            //writeline bruges for at skifte til en ny linje når den næste gemte linje skal udskrives.
                            file.WriteLine(".");
                        }
                        //tekst udskrives i konsollen
                        Console.WriteLine("Din oplysninger er nu blevet gemt i vores Database.");
                        Console.WriteLine("Tak fordi du tilmeldt dig til vores Nyhedsbrev.");

                        //skærmen renses så personlige informationer ikke kan ses af den næste bruger.
                        Console.Clear();
                        //break sørger for at switchen går tilbage til start i stedet for at gå videre til næste case.
                        break;


                    case "2":

                        string text = System.IO.File.ReadAllText(@"C:\Users\lucas\OneDrive\Skrivebord\prøve\Database.txt");

                        System.Console.WriteLine("Contents of WriteText.txt = {0}", text);

                        string[] lines = System.IO.File.ReadAllLines(@"C:\Users\lucas\OneDrive\Skrivebord\prøve\Database.txt");

                        System.Console.WriteLine("Contents of WriteLines2.txt = ");
                        foreach (string line in lines)
                        {
                            Console.WriteLine("\t" + line);
                        }

                        Console.WriteLine("Press any key to exit.");
                        break;

                    //Case 9
                    case "9":
                        //tekst udskrives og brugeren bedes om input.
                        Console.Write("Indtast password: ");
                        //brugerens input bearbejdes.
                        password = Console.ReadLine();
                        //brugerens input bruges til at beslutte om programmet skal afsluttes eller om programmet skal fortsætte.
                        //det er her tanken at kun dem der har adgang til kodeordet kan lukke programmet.
                        if (password != "Ab123456") tast = " ";
                        //break sørger for at switchen går tilbage til start i stedet for at gå videre til næste case.
                        break;

                    //default et den switch der hentes hvis der trykkes på andet end de angivne taster og cases. 
                    default:
                        //break sørger for at switchen går tilbage til start i stedet for at gå videre til næste case.
                        break;
                }


                //while hænger sammen med do, og er det krav der skal mødes for at do løkken stopper.
            } while (tast != "9");

            //hele programmet læses og udskrives.
            Console.ReadKey();
        }
    }
}
