import mate

def is_fibonacci(num):
    def is_perfect_square(x):
        s = int(math.sqrt(x))
        return s * s == x

    # A number is Fibonacci if one of these is a perfect square:
    # 5*n^2 + 4 or 5*n^2 - 4
    return is_perfect_square(5 * num * num + 4) or is_perfect_square(5 * num * num - 4)

if __name__ == "__main__":
    n = 34
    print(f"Is {n} a Fibonacci number? {is_fibonacci(n)}")

