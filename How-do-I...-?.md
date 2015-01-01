# Add CORS headers

```ruby

def finish_request
  response.headers['Access-Control-Allow-Origin'] = '*'
  response.headers['Access-Control-Allow-Headers'] = '.....'
end

```