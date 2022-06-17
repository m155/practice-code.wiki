//Reversing string using String inbuilt

// Online Java Compiler
// Use this editor to write, compile and run your Java code online

class ReverseChar{
    
    public static void main (String args[]){
        
        String str = "Automation";
        
        StringBuilder sb = new StringBuilder();
        
        sb.append(str);
        sb = sb.reverse();
        
        System.out.print(sb);
    }
}