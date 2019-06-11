<pre>
<code>
#include <iostream>


class AbstractClass
{
public:
	AbstractClass() {}
	virtual ~AbstractClass() {}

	virtual void operation() = 0;
};


class ConcreteClass : public AbstractClass
{
public:
	ConcreteClass() {}
	virtual ~ConcreteClass() {}

	void operation()
	{
		std::cout << "operation" << std::endl;
	}
};

#-----------------------------------------------------------------------

int main(int argc, char** argv)
{
	AbstractClass* a = new ConcreteClass;
	a->operation();

	return 0;
}

</code>
</pre>