# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_06:23:19-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,945 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Manampitiya — Alert; 🟡 Urawa — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 06:23:19 | Panadugama (Nilwala Ganga) | 5.21 | 🟡 Alert | 0.120 | 🔺 Rising |
| 2026-12-15 06:21:48 | Urawa (Nilwala Ganga) | 2.70 | 🟡 Alert | -0.174 |  |
| 2026-12-15 06:14:12 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | -0.015 |  |
| 2026-12-15 06:11:37 | Thalgahagoda (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.257 | 🔺 Rising |
| 2026-12-15 06:10:19 | Pitabeddara (Nilwala Ganga) | 3.80 | 🟢 Normal | 0.000 |  |
| 2026-12-15 06:07:15 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-15 06:06:56 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | -0.400 |  |
| 2026-12-15 06:06:33 | Holombuwa (Kelani Ganga) | 1.23 | 🟢 Normal | -0.188 |  |
| 2026-12-15 06:05:51 | Moragaswewa (Deduru Oya) | 3.90 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-15 06:05:33 | Deraniyagala (Kelani Ganga) | 1.52 | 🟢 Normal | -0.180 |  |
| 2026-12-15 06:05:28 | Badalgama (Maha Oya) | 3.92 | 🟢 Normal | 0.461 | 🔺 Rising |
| 2026-12-15 06:05:26 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | -0.400 |  |
| 2026-12-15 06:05:17 | Nagalagam Street (Kelani Ganga) | 0.75 | 🟢 Normal | -0.016 |  |
| 2026-12-15 06:04:52 | Peradeniya (Mahaweli Ganga) | 3.53 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-15 06:04:52 | Nakkala (Kumbukkan Oya) | 1.58 | 🟢 Normal | -0.019 |  |
| 2026-12-15 06:04:34 | Kithulgala (Kelani Ganga) | 1.74 | 🟢 Normal | -0.039 |  |
| 2026-12-15 06:04:32 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-15 06:04:20 | Siyambalanduwa (Heda Oya) | 1.11 | 🟢 Normal | -0.020 |  |
| 2026-12-15 06:03:49 | Kuda Oya (Kirindi Oya) | 1.88 | 🟢 Normal | -0.084 |  |
| 2026-12-15 06:03:48 | Putupaula (Kalu Ganga) | 0.91 | 🟢 Normal | 0.686 | 🔺 Rising |
| 2026-12-15 06:03:38 | Magura (Kalu Ganga) | 1.82 | 🟢 Normal | -0.017 |  |
| 2026-12-15 06:03:37 | Glencourse (Kelani Ganga) | 12.75 | 🟢 Normal | -0.082 |  |
| 2026-12-15 06:03:23 | Thanamalwila (Kirindi Oya) | 2.06 | 🟢 Normal | -0.198 |  |
| 2026-12-15 06:03:20 | Moraketiya (Walawe Ganga) | 2.40 | 🟢 Normal | 0.164 | 🔺 Rising |
| 2026-12-15 06:03:14 | Giriulla (Maha Oya) | 4.07 | 🟢 Normal | -0.139 |  |
| 2026-12-15 06:02:46 | Manampitiya (Mahaweli Ganga) | 3.15 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-15 06:02:42 | Nawalapitiya (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-15 06:02:35 | Ellagawa (Kalu Ganga) | 6.36 | 🟢 Normal | 0.229 | 🔺 Rising |
| 2026-12-15 06:02:34 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-15 06:02:26 | Thawalama (Gin Ganga) | 1.95 | 🟢 Normal | 0.246 | 🔺 Rising |
| 2026-12-15 06:02:25 | Katharagama (Menik Ganga) | 0.13 | 🟢 Normal | -0.022 |  |
| 2026-12-15 06:02:25 | Dunamale (Aththanagalu Oya) | 2.12 | 🟢 Normal | 0.000 |  |
| 2026-12-15 06:02:08 | Hanwella (Kelani Ganga) | 3.70 | 🟢 Normal | 0.292 | 🔺 Rising |
| 2026-12-15 06:01:11 | Weraganthota (Mahaweli Ganga) | -0.33 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-15 06:00:20 | Rathnapura (Kalu Ganga) | 4.29 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-15 06:00:19 | Horowpothana (Yan Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-15 06:00:12 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | -0.040 |  |
| 2026-12-15 06:00:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.10 | 🟢 Normal | -0.061 |  |
| 2026-12-15 05:55:56 | Putupaula (Kalu Ganga) | 0.82 | 🟢 Normal | 0.686 | 🔺 Rising |
| 2026-12-15 05:55:18 | Thalgahagoda (Nilwala Ganga) | 0.63 | 🟢 Normal | 0.257 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 06:23:19 | Panadugama (Nilwala Ganga) | 5.21 | 🟡 Alert | 0.120 | 🔺 Rising |
| 2026-12-15 06:02:46 | Manampitiya (Mahaweli Ganga) | 3.15 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-15 06:21:48 | Urawa (Nilwala Ganga) | 2.70 | 🟡 Alert | -0.174 |  |
| 2026-12-15 06:03:48 | Putupaula (Kalu Ganga) | 0.91 | 🟢 Normal | 0.686 | 🔺 Rising |
| 2026-12-15 06:05:28 | Badalgama (Maha Oya) | 3.92 | 🟢 Normal | 0.461 | 🔺 Rising |
| 2026-12-15 06:02:08 | Hanwella (Kelani Ganga) | 3.70 | 🟢 Normal | 0.292 | 🔺 Rising |
| 2026-12-15 06:11:37 | Thalgahagoda (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.257 | 🔺 Rising |
| 2026-12-15 06:02:26 | Thawalama (Gin Ganga) | 1.95 | 🟢 Normal | 0.246 | 🔺 Rising |
| 2026-12-15 06:02:35 | Ellagawa (Kalu Ganga) | 6.36 | 🟢 Normal | 0.229 | 🔺 Rising |
| 2026-12-15 06:03:20 | Moraketiya (Walawe Ganga) | 2.40 | 🟢 Normal | 0.164 | 🔺 Rising |
| 2026-12-15 06:00:20 | Rathnapura (Kalu Ganga) | 4.29 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-15 06:04:32 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-15 06:01:11 | Weraganthota (Mahaweli Ganga) | -0.33 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-15 06:05:51 | Moragaswewa (Deduru Oya) | 3.90 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-15 06:04:52 | Peradeniya (Mahaweli Ganga) | 3.53 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-15 06:02:34 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-15 06:00:19 | Horowpothana (Yan Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:04:34 | Galgamuwa (Mee Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-15 06:10:19 | Pitabeddara (Nilwala Ganga) | 3.80 | 🟢 Normal | 0.000 |  |
| 2026-12-15 06:02:25 | Dunamale (Aththanagalu Oya) | 2.12 | 🟢 Normal | 0.000 |  |
| 2026-12-15 06:07:15 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:01:49 | Thanthirimale (Malwathu Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-15 06:02:42 | Nawalapitiya (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-15 06:14:12 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | -0.015 |  |
| 2026-12-15 06:05:17 | Nagalagam Street (Kelani Ganga) | 0.75 | 🟢 Normal | -0.016 |  |
| 2026-12-15 06:03:38 | Magura (Kalu Ganga) | 1.82 | 🟢 Normal | -0.017 |  |
| 2026-12-15 06:04:52 | Nakkala (Kumbukkan Oya) | 1.58 | 🟢 Normal | -0.019 |  |
| 2026-12-15 06:04:20 | Siyambalanduwa (Heda Oya) | 1.11 | 🟢 Normal | -0.020 |  |
| 2026-12-15 06:02:25 | Katharagama (Menik Ganga) | 0.13 | 🟢 Normal | -0.022 |  |
| 2026-12-15 06:04:34 | Kithulgala (Kelani Ganga) | 1.74 | 🟢 Normal | -0.039 |  |
| 2026-12-15 06:00:12 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | -0.040 |  |
| 2026-12-15 06:00:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.10 | 🟢 Normal | -0.061 |  |
| 2026-12-15 06:03:37 | Glencourse (Kelani Ganga) | 12.75 | 🟢 Normal | -0.082 |  |
| 2026-12-15 06:03:49 | Kuda Oya (Kirindi Oya) | 1.88 | 🟢 Normal | -0.084 |  |
| 2026-12-15 06:03:14 | Giriulla (Maha Oya) | 4.07 | 🟢 Normal | -0.139 |  |
| 2026-12-15 06:05:33 | Deraniyagala (Kelani Ganga) | 1.52 | 🟢 Normal | -0.180 |  |
| 2026-12-15 06:06:33 | Holombuwa (Kelani Ganga) | 1.23 | 🟢 Normal | -0.188 |  |
| 2026-12-15 06:03:23 | Thanamalwila (Kirindi Oya) | 2.06 | 🟢 Normal | -0.198 |  |
| 2026-12-15 06:06:56 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | -0.400 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)