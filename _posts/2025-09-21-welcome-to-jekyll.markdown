---
layout: post
title:  "Learning Progress!"
date:   2025-09-21 15:59:51 +0800
categories: jekyll update
---
<table>
  <thead>
    <tr>
      <th>周任务</th>
      <th>量化数据</th>
      <th>目前完成情况</th>
      <th>凭证</th>
    </tr>
  </thead>
  <tbody>
    {% for item in site.data.tasks %}
    <tr>
      <td>{{ item.task }}</td>
      <td>{{ item.target }}</td>
      <td style="width:200px;">
        <div style="background:#eee; width:100%; height:20px; border-radius:4px; position: relative;">
          <div style="width:{{ item.progress }}%; background:#4CAF50; height:100%; border-radius:4px;"></div>
          <span style="position:absolute; left:50%; top:0; transform:translateX(-50%); 
                       color:{% if item.progress > 50 %}white{% else %}black{% endif %}; 
                       font-weight:bold;">
            {{ item.progress }}%
          </span>
        </div>
      </td>
      <td><a href="{{ item.dropbox }}" target="_blank">查看</a></td>
    </tr>
    {% endfor %}
  </tbody>
</table>












