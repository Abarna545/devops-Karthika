Hello Gradle

Simple Java program that prints "Hello gradle" using Guava Joiner.

Code
package com.examples;

import com.google.common.base.Joiner;

public class Main {
    public static void main(String[] args) {
        String[] words = {"Hello", "gradle"};
        String joinedWords = Joiner.on(" ").join(words);
        System.out.println(joinedWords);
    }
}

Gradle Dependency
implementation 'com.google.guava:guava:33.0.0-jre'

Run
gradle run


Output:

Hello gradle

   
