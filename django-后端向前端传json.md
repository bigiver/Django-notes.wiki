1.django向前端传中文数据，需要设置ensure_ascii=False才能正常显示中文
return render(request,'form_basic.html',{'domain':json.dumps(domain,ensure_ascii=False),'types':json.dumps(types,ensure_ascii=False),'level':json.dumps(level,ensure_ascii=False)})

2.django向前端传递son数据，view代码将数据转换成json格式：json.dumps(types,ensure_ascii=False)
  a) 前端js代码中接收：var domainList = {{ domain | safe }}; #domainList是son对象
          var domainList = ‘{{ domain | safe }}’；#domainList是字符串，并且用$.parseJSON(domainList）也无法转换成json对象
  b)前端HTML中接收：{{ domain }}

3.json对象转换成string ：var ds = $.stringifyJSON(domainList); 
4.string转成son对象：var domainJSON = $.parseJSON(domainList);