    (instance, args[]) =>
    {
        switch(Class.Id)
        {
            case <Fixnum.Id>:
            {
                // when more than one overload:
                
                if(args[0] is Fixnum)
                {
                    if(Condition.Valid)
                    {
                        return Test((int) (Fixnum) args[0]);
                    }
                }
                else if(args[0] is String)
                {
                    if(Condition.Valid)
                    {
                        return Test((string) (String) args[0]);
                    }
                }
                else
                {
                    var type = args[0].GetType();
                    throw new TypeError($"argument 0 with type {type} is invalid");
                }
            }
        }
    }