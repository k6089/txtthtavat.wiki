Welcome to the txtthtavat wiki!

Demo08 hommat
T2kauppa
Program.cs
namespace Kotitehtäviä
{
    class Program
    {
        static void Main(string[] args)
        {
            List<Product> products = new List<Product>();

            products.Add(new Product { Ostos = "Milk", Hinta = 1.4 });
            products.Add(new Product { Ostos = "Beer", Hinta = 2.2 });
            products.Add(new Product { Ostos = "Butter", Hinta = 3.2 });
            products.Add(new Product { Ostos = "Cheese", Hinta = 4.2 });

            foreach (Product product in products)
            {
                Console.WriteLine(product.ToString());
            }
            
        }
    }
}
************
Product.cs
namespace Kotitehtäviä
{
    class Product
    {
        public string Ostos { get; set; }
        public double Hinta { get; set; }

        public override string ToString()
        {
            return "Ostos : " + Ostos + " " + Hinta + "e";
        }
    }
}



T5laskin
namespace T5
{
    class Program
    {
        
        static void Main(string[] args)
        {

            
            double[] array = { 1.0, 2.0, 3.3, 5.5, 6.3, -4.5, 12.0 };

            ArrayCalcs.Lasku(array);
        }
    }
}
*******************
ArrayCalcs.cs
namespace T5
{
    public class ArrayCalcs
    {
        public static void Lasku(double[] x)
        {
            double[] array = x;

           // double Sum = array.Sum();
           // double Average = array.Average();
           // double Min = array.Min();
           // double Max = array.Max();

            Console.WriteLine("Sum = {0:f2}", array.Sum());
            Console.WriteLine("Ave = {0:f2}", array.Average());
            Console.WriteLine("Min = {0:f2}", array.Min());
            Console.WriteLine("Max = {0:f2}", array.Max());
        }
    } 

}




T6kuitti
program.cs
namespace T6
{
    class Program
    {
        static void Main(string[] args)
        {
            List<Pohja> kuitti = new List<Pohja>();

            kuitti.Add(new Pohja { Name = "Milk", Price = 1.75, Quantity = 1 });
            kuitti.Add(new Pohja { Name = "Beer", Price = 5.25, Quantity = 1 });
            kuitti.Add(new Pohja { Name = "Butter", Price = 2.52, Quantity = 1 });

            string Customer;
            double total = 0;

            Console.Write("Who was shopping ?  ");
            Customer = Console.ReadLine();

            

            Console.Clear();

            Console.WriteLine("Customer " + Customer + "'s invoice:\n=================================");

            foreach (Pohja summa in kuitti)
            {
                Console.WriteLine(summa.ToString());
            }
            Console.WriteLine("=================================");

        }
    }
}

*********************************

Pohja.cs
namespace T6
{
    class Pohja
    { 
        public string Name { get; set; }
        public double Price { get; set; }
        public int Quantity { get; set; }

       
     