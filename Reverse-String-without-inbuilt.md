//method 1:==============

class ReverseChar{
    
    public static void main(String[] args) {

        String str = "Automation";
        
        char chars[]= str.toCharArray();
        
        for(int i=chars.length-1; i>=0; i--){
            System.out.print(chars[i]);
        }
    }
}

//method 2:==============

class ReverseChar{
    
    public static void main(String[] args) {

        String str = "Automation";
        
        String[] str2 = str.split("");
        
        for(int i=str2.length-1; i>=0; i--){
            System.out.print(str2[i]);
        }
    }
}

//method 3:==============
import java.util.Scanner;

class ReverseChar{
    
    public static void main(String[] args) {

        String original, reverse = "";
        
        System.out.println("Enter your string:");
        
        Scanner in = new Scanner(System.in);
        
        original = in.nextLine();
        
        int length = original.length();
        
        for(int i=length-1; i>=0; i--){
            reverse = reverse+original.charAt(i);
        }
        System.out.println(reverse);
    }
}
