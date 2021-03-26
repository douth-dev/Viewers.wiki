Neste repositório, o envio do PatientName pode ser feito de duas formas:

 - Via string (não oficial)

	    {
	      "studies": [{
	        ...
	        "series": [{
	          ...
	          "instances": [{
	            "url": "dicomweb://.......",
	            "metadata": {
	              ...
	              "PatientName": "JOSE PAULINO",
	              ...
	            }
	          }]
	        }]
	      }]
	    }
	    
 - Via objeto (oficial)

	    {
	      "studies": [{
	        ...
	        "series": [{
	          ...
	          "instances": [{
	            "url": "dicomweb://.......",
	            "metadata": {
	              ...
	              "PatientName": {
		              "Alphabetic": "JOSE PAULINO"
	              },
	              ...
	            }
	          }]
	        }]
	      }]
	    }
