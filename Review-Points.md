Array backed collections like ArrayList, Vector don't shrink when elements are removed.

When you are implementing custom array based collections (like stack/list .. etc), always assign null to the array index where you removed the element. Otherwise object will not be garbage as someone is referring it.