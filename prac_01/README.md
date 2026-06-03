# Practical 01
from random import *
random_number = randint(1,100)
print(random_number)


def main():
    print(calculate(3, 5))
    print_line(3, 5)
    print(is_even(3))
    movie_hours, movie_minutes = convert_movie_duration(5)
    print(movie_hours, movie_minutes)
    print(format_date(*date))

#2
def print_line(number,char):
    print(number*char )

#3
def calculate(number,char):
    return number*char

def is_even(number):
    return number % 2 == 0
#   if number % 2==0:
#     return true
#   else:
#     return false

def convert_movie_duration(movie_duration):
    movie_hours= movie_duration // 60
    movie_minutes = movie_duration % 60
    return movie_hours, movie_minutes


def format_date(day:int,month:int,year:int)->str:
    return f'{day}/{month}/{year}'
date = [15,3,1974]
print(format_date(*date))





print(calculate(3,5))
print_line(3,5)
print(is_even(3))
movie_hours,movie_minutes = convert_movie_duration(5)
print(movie_hours,movie_minutes)