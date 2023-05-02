# Usage

## Code Explanation
`using System;

namespace NN
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Sigmoid sigmoid = new Sigmoid();
            Linear linearlinear = new Linear(); 
            var topology = new Topology(3, 1, 0.01, 2);
            var neuralNetwork = new NeuralNetwork(topology, sigmoid, sigmoid, sigmoid);
            var expected = new double[8] { 0, 1, 0, 0, 1, 1, 0, 1 };
            var inputs = new double[,]
            {
                {0,0,0 },
                {0,0,1 },
                {0,1,0 },
                {0,1,1 },
                {1,0,0 },
                {1,0,1 },
                {1,1,0 },
                {1,1,1 },
            };
            neuralNetwork.Learn(expected, inputs, 5000);

            Console.WriteLine(neuralNetwork.Predict(0, 0, 0).Output > 0.5);
            Console.WriteLine(neuralNetwork.Predict(0, 0, 1).Output > 0.5);
            Console.WriteLine(neuralNetwork.Predict(0, 1, 0).Output > 0.5);
            Console.WriteLine(neuralNetwork.Predict(0, 1, 1).Output > 0.5);
            Console.WriteLine(neuralNetwork.Predict(1, 0, 0).Output > 0.5);
            Console.WriteLine(neuralNetwork.Predict(1, 0, 1).Output > 0.5);
            Console.WriteLine(neuralNetwork.Predict(1, 1, 0).Output > 0.5);
            Console.WriteLine(neuralNetwork.Predict(1, 1, 1).Output > 0.5);

            Console.ReadLine();
        }

    }
    public class Sigmoid : IActivationFunction
    {
        public double Activation(double x)
        {
            return 1 / (1 + Math.Pow(Math.E, -x));
        }

        public double Derrative(double x)
        {
            return this.Activation(x) * (1-this.Activation(x));
        }
    }
    public class Linear : IActivationFunction
    {
        public double Activation(double x)
        {
            return x;
        }

        public double Derrative(double x)
        {
            return x;
        }
    }
}
`
The given code is a C# program which defines a neural network with the help of multiple classes.

`static void Main(string[] args)` is the main method of the program which initializes the neural network, trains it, and makes predictions based on the trained model.

First, an instance of the `Sigmoid` class is created in order to define the activation function used by the neural network. Then, an instance of the `Linear` class is created to define the cost function.

`var topology = new Topology(3, 1, 0.01, 2);` creates an instance of the `Topology` class which defines the structure of the neural network. The parameters passed to the constructor represent the number of input neurons (3), the number of output neurons (1), the learning rate (0.01), and the number of hidden layers (2).

`var neuralNetwork = new NeuralNetwork(topology, sigmoid, sigmoid, sigmoid);` creates an instance of the `NeuralNetwork` class which takes the `topology` object and three instances of the `Sigmoid` class as arguments. These sigmoid instances define the activation function for the input layer, hidden layers, and output layer, respectively.

`var expected = new double[8] { 0, 1, 0, 0, 1, 1, 0, 1 };` defines the expected output values for each of the eight input combinations to the neural network.

`var inputs = new double[,]` is a two-dimensional array which defines the input values for each of the eight input combinations. Each row represents an input combination and each column represents a separate input.

`neuralNetwork.Learn(expected, inputs, 5000);` trains the neural network using the `Learn` method. The parameters passed to the method are the expected output values, the input values, and the number of training iterations.

Finally, the program makes predictions based on the trained model using the `Predict` method for each of the eight input combinations. The output of each prediction is compared to 0.5 in order to determine whether the neural network predicts a 1 or a 0 for each input combination.

`Console.ReadLine();` waits for user input before exiting the program.

`public class Sigmoid : IActivationFunction` defines the `Sigmoid` class which implements the `IActivationFunction` interface. The `Activation` method returns the output of the sigmoid function given an input value. The `Derrative` method returns the derivative of the sigmoid function given an input value.