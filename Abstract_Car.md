abstract class SuperCar{
	abstract void run();	
	void refuel() {			
		System.out.println("C300加300塊");
	}
}
abstract class Benz extends SuperCar{
	
}
class GT63 extends Benz{		
	public void run() {			
		System.out.println("安全駕駛中......");
	}
}
public class Abstract_Car {
	public static void main(String args []) {
		GT63 Benz = new GT63();
		Benz.refuel();
		Benz.run();
	}
}