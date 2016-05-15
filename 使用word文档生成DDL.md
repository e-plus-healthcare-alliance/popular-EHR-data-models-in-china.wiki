
## 使用如下程序从word文档中得到html
```
package com.junweiyihao.datamodel.datamodel;

import java.io.File;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.OutputStreamWriter;
import java.util.Set;

import org.zwobble.mammoth.DocumentConverter;
import org.zwobble.mammoth.Result;

public class ConvertWord2HTML {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		DocumentConverter converter = new DocumentConverter();
		Result<String> result;
		try {
			result = converter.convertToHtml(new File(
					"resources/datastru20061213-01.docx"));
			String html = result.getValue(); // The generated HTML
			Set<String> warnings = result.getWarnings(); // Any warnings during
															// conversion
			System.out.println(html);
			File file = new File("resources/yh.html");
			if (!file.exists())
				file.createNewFile();
            OutputStreamWriter out = new OutputStreamWriter(new FileOutputStream(file),"UTF-8");  

			out.write(html);

			out.close();

		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}

	}

}
```
## 将HTML转换成DDL SQL
```

1. run python -m SimpleHTTPServer in the folder of the file.
2. use the url http://127.0.0.1:8000/d377b509fe39495e169629c76de9fb54.html to visit the file.
```
https://github.com/alexanderjfink/messy2sql
