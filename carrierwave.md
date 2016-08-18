carrierwave新增version要执行的脚本
Recreate and reprocess your files stored
https://github.com/carrierwaveuploader/carrierwave/wiki/How-to:-Recreate-and-reprocess-your-files-stored-on-fog

```ruby
LiveStudio::Course.find_each do |ym|
  begin
    ym.publicize.cache_stored_file!
    ym.publicize.retrieve_from_cache!(ym.publicize.cache_name)
    ym.publicize.recreate_versions!
    ym.save!
  rescue => e
    puts  "ERROR: YourModel: #{ym.id} -> #{e.to_s}"
  end
end
```