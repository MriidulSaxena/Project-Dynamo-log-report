There is an Apache-style access log at /app/access.log.

Analyze the log and write a JSON report to /app/report.json.

Success criteria:

1. Count the total number of requests.
2. Count the number of unique client IP addresses.
3. Determine the most frequently requested request path.
4. Write a JSON object to /app/report.json containing exactly these keys:
   - total_requests
   - unique_ips
   - top_path