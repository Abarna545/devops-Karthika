#to print hello gradle 
package com.examples
import com.google.common.base.joiner;
public class Main{
    public static void main(String[] args)
    {
        String[] words={"Hello","gradle"};
        String joinedwords=joiner.on(" ").joined(words)
        System.out.println(joinedwords)
    }
}
    

   
