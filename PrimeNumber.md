class PrimeNumber {
    public static void main(String[] args) {
        //System.out.println("Hello, World!"); 
        //System.out.println(pn.isPrime(10));
        PrimeNumber pn = new PrimeNumber();
        int range = 100;
        
        for(int i=0; i<range; i++){
            if(pn.isPrime(i)){
                System.out.println(i+" is a Prime Number");
            }
        }
    }
    
    public boolean isPrime(int n){
        if (n<=1){
            return false;
        }
        else if (n==2){
            return true;
        }
        
        for (int i=2; i<=Math.sqrt(n); i++){
            if (n%i==0){
                return false;
            }
        }
        return true;
    }
}
