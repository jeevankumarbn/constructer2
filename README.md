class student:
    def __init__(self,name,marks):
        self.name = name
        self.marks = marks

    def info(self):
        print(f"{self.name} has scored {self.marks}")

student1 = student("Jeevan",98)
student2 = student("Jacob",69)


student1.info()
student2.info()
