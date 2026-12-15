# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_20:17:48-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,492 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 20:17:48 | Pitabeddara (Nilwala Ganga) | 1.22 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-15 20:13:24 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | -0.017 |  |
| 2026-12-15 20:13:12 | Moragaswewa (Deduru Oya) | 3.43 | 🟢 Normal | -0.060 |  |
| 2026-12-15 20:12:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.30 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-15 20:11:25 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-15 20:09:05 | Baddegama (Gin Ganga) | 2.19 | 🟢 Normal | -0.018 |  |
| 2026-12-15 20:06:40 | Putupaula (Kalu Ganga) | 1.15 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-15 20:06:38 | Glencourse (Kelani Ganga) | 10.45 | 🟢 Normal | -0.191 |  |
| 2026-12-15 20:06:28 | Hanwella (Kelani Ganga) | 2.91 | 🟢 Normal | -0.070 |  |
| 2026-12-15 20:06:24 | Giriulla (Maha Oya) | 2.23 | 🟢 Normal | -0.020 |  |
| 2026-12-15 20:06:12 | Badalgama (Maha Oya) | 3.42 | 🟢 Normal | -0.042 |  |
| 2026-12-15 20:06:08 | Peradeniya (Mahaweli Ganga) | 3.33 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-15 20:05:53 | Holombuwa (Kelani Ganga) | 0.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 20:05:35 | Moraketiya (Walawe Ganga) | 3.08 | 🟡 Alert | -0.023 |  |
| 2026-12-15 20:05:25 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-15 20:04:43 | Deraniyagala (Kelani Ganga) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-15 20:04:42 | Manampitiya (Mahaweli Ganga) | 3.12 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-15 20:04:26 | Horowpothana (Yan Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-15 20:04:05 | Ellagawa (Kalu Ganga) | 7.65 | 🟢 Normal | -0.053 |  |
| 2026-12-15 20:03:39 | Kithulgala (Kelani Ganga) | 1.87 | 🟢 Normal | -0.079 |  |
| 2026-12-15 20:03:14 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 20:02:59 | Thawalama (Gin Ganga) | 2.16 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-15 20:02:45 | Urawa (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-15 20:02:09 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | -0.016 |  |
| 2026-12-15 20:02:09 | Thaldena (Mahaweli Ganga) | 0.89 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 20:01:46 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-15 20:01:40 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 20:01:29 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.046 |  |
| 2026-12-15 20:01:27 | Rathnapura (Kalu Ganga) | 2.65 | 🟢 Normal | -0.082 |  |
| 2026-12-15 20:01:24 | Dunamale (Aththanagalu Oya) | 2.24 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-15 20:01:23 | Padiyathalawa (Maduru Oya) | 1.26 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-15 20:01:20 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-15 20:01:10 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 20:00:55 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | -0.030 |  |
| 2026-12-15 20:00:08 | Nakkala (Kumbukkan Oya) | 1.43 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 20:04:42 | Manampitiya (Mahaweli Ganga) | 3.12 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-15 20:05:35 | Moraketiya (Walawe Ganga) | 3.08 | 🟡 Alert | -0.023 |  |
| 2026-12-15 20:06:40 | Putupaula (Kalu Ganga) | 1.15 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-15 20:11:25 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-15 20:01:24 | Dunamale (Aththanagalu Oya) | 2.24 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-15 20:12:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.30 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-15 20:17:48 | Pitabeddara (Nilwala Ganga) | 1.22 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-15 20:01:23 | Padiyathalawa (Maduru Oya) | 1.26 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-15 20:06:08 | Peradeniya (Mahaweli Ganga) | 3.33 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-15 20:02:59 | Thawalama (Gin Ganga) | 2.16 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-15 20:02:09 | Thaldena (Mahaweli Ganga) | 0.89 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 20:03:14 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 20:05:53 | Holombuwa (Kelani Ganga) | 0.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 20:01:40 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 20:04:26 | Horowpothana (Yan Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:04:12 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:01:30 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-15 20:01:20 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-15 20:01:10 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 20:05:25 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-15 20:01:46 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-15 20:00:08 | Nakkala (Kumbukkan Oya) | 1.43 | 🟢 Normal | -0.010 |  |
| 2026-12-15 20:04:43 | Deraniyagala (Kelani Ganga) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-15 20:02:45 | Urawa (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-15 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.62 | 🟢 Normal | -0.011 |  |
| 2026-12-15 20:02:09 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | -0.016 |  |
| 2026-12-15 20:13:24 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | -0.017 |  |
| 2026-12-15 20:09:05 | Baddegama (Gin Ganga) | 2.19 | 🟢 Normal | -0.018 |  |
| 2026-12-15 20:06:24 | Giriulla (Maha Oya) | 2.23 | 🟢 Normal | -0.020 |  |
| 2026-12-15 20:00:55 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | -0.030 |  |
| 2026-12-15 20:06:12 | Badalgama (Maha Oya) | 3.42 | 🟢 Normal | -0.042 |  |
| 2026-12-15 20:01:29 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.046 |  |
| 2026-12-15 20:04:05 | Ellagawa (Kalu Ganga) | 7.65 | 🟢 Normal | -0.053 |  |
| 2026-12-15 20:13:12 | Moragaswewa (Deduru Oya) | 3.43 | 🟢 Normal | -0.060 |  |
| 2026-12-15 20:06:28 | Hanwella (Kelani Ganga) | 2.91 | 🟢 Normal | -0.070 |  |
| 2026-12-15 19:03:34 | Panadugama (Nilwala Ganga) | 4.73 | 🟢 Normal | -0.074 |  |
| 2026-12-15 20:03:39 | Kithulgala (Kelani Ganga) | 1.87 | 🟢 Normal | -0.079 |  |
| 2026-12-15 20:01:27 | Rathnapura (Kalu Ganga) | 2.65 | 🟢 Normal | -0.082 |  |
| 2026-12-15 20:06:38 | Glencourse (Kelani Ganga) | 10.45 | 🟢 Normal | -0.191 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)