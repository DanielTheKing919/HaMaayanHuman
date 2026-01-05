class Heart:
    def __init__(self,blood_type,heart_rate,cardiac_output):
        self.blood_type=blood_type
        self.heart_rate=heart_rate
        self.cardiac_output=cardiac_output
    
    def __str__(self):
        return f"{self.blood_type},{self.heart_rate},{self.cardiac_output}"

    def hearts_chambers(self,n):
        print(n+"s heart has 4 chambers")

humans_heart=Heart(input("enter the heart's blood type"),input("enter the heart's heart rate"),input("enter the heart's cardiac output"))                
print(humans_heart)
humans_heart.hearts_chambers("eden")
