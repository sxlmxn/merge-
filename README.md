function getMerge(num1,num2,num3)
{
    let arr1=num1;
    let arr2=num2;
    let arr3=num3;
    let mergedArr=arr1.concat(arr2);
    let mergedArr2=mergedArr.concat(arr3).sort((a,b)=>   {   return a - b
        
    })
    return mergedArr2;
}
console.log(getMerge([1,4,5],[1,3,4],[2,6]));
