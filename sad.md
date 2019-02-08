To upload database dump of blogs to s3, run the following script:
```ruby
databases = ['project1_development']
databases.each do |database|
  mysql_dump_command = "mysqldump #{database}"
  mysql_dump_command +=" -uroot"
  mysql_dump_command += " -proot"
  mysql_dump_command += " --single-transaction"
  mysql_dump_command += " > #{database}_dump"
  puts mysql_dump_command
  system mysql_dump_command
  system "gzip #{database}_dump"
  compressed_dump_file= "#{database}_dump.gz"
  puts "Encryption start" 
  system  "openssl enc -aes-256-cbc -salt -in #{compressed_dump_file} -out #{compressed_dump_file}.enc -k 'testing'"
  system "rm #{compressed_dump_file}"
  compressed_dump_file = compressed_dump_file + ".enc"
  puts compressed_dump_file
  ##tested code above##

  puts "Upload start"
  CONFIG= YAML.load_file("#{Rails.root}/config/s3.yml")[Rails.env]

  s3 = AWS::S3.new(:access_key_id     => CONFIG['access_key_id'], 
                   :secret_access_key => CONFIG['secret_access_key'],
                   :use_ssl           => true)
  s3_bucket = s3.buckets[CONFIG['dump_bucket']]
  obj       = s3_bucket.objects[File.basename(compressed_dump_file)]
  obj.write Pathname.new compressed_dump_file

end
```