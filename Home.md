Liskov Substitution Principle


`   


    public interface ICustomer
    {
        void GetDiscount();
    }


    public class GoldCustomer : ICustomer
    {
        public void GetDiscount()
        {
            Console.WriteLine("GoldCustomer"); 
        }

    }
    public class SilverCustomer : ICustomer
    {
        public void GetDiscount()
        {
            Console.WriteLine("SilverCustomer");
        }
    }
    static void Main(string[] args)
    {
            ICustomer customer = new GoldCustomer();
            customer.GetDiscount();

            customer = new SilverCustomer();
            customer.GetDiscount();
     }
`