
namespace Different_DateTime_Help
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("/////////////////////////////////////////////////////");
            var date01 = new DateTime(2008, 5, 1, 8, 30, 52);
            Console.WriteLine(date01);

            Console.WriteLine("/////////////////////////////////////////////////////");

            var date02 = DateTime.Now;
            var date03 = DateTime.UtcNow;
            var date04 = DateTime.Today;
            Console.WriteLine(date02);
            Console.WriteLine(date03);
            Console.WriteLine(date04);

            Console.WriteLine("/////////////////////////////////////////////////////");

            var Tomorrow = date02.AddDays(10);
            Console.WriteLine(Tomorrow);

            Console.WriteLine("/////////////////////////////////////////////////////");

            Console.WriteLine(date02.ToLongDateString());
            Console.WriteLine(date02.ToShortDateString());
            Console.WriteLine(date02.ToLongTimeString());
            Console.WriteLine(date02.ToShortTimeString());

            Console.WriteLine("/////////////////////////////////////////////////////");

            Console.WriteLine(date02.ToString());
            Console.WriteLine(date02.ToString("yy-mm-dd"));

            Console.WriteLine("/////////////////////////////////////////////////////");

            Console.ReadLine();
        }        
    }
}

