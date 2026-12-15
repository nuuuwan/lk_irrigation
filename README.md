# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_10:32:42-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,108 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Moraketiya — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **42** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 10:32:42 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-15 10:24:00 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | -0.079 |  |
| 2026-12-15 10:10:15 | Moragaswewa (Deduru Oya) | 3.96 | 🟢 Normal | -0.009 |  |
| 2026-12-15 10:09:11 | Urawa (Nilwala Ganga) | 1.46 | 🟢 Normal | -0.083 |  |
| 2026-12-15 10:09:07 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-15 10:08:54 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | -0.120 |  |
| 2026-12-15 10:07:04 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.000 |  |
| 2026-12-15 10:06:20 | Badalgama (Maha Oya) | 4.43 | 🟢 Normal | -0.061 |  |
| 2026-12-15 10:05:56 | Deraniyagala (Kelani Ganga) | 1.04 | 🟢 Normal | 2.323 | 🔺 Rising |
| 2026-12-15 10:05:50 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | -0.029 |  |
| 2026-12-15 10:05:27 | Putupaula (Kalu Ganga) | 0.85 | 🟢 Normal | -0.039 |  |
| 2026-12-15 10:05:25 | Deraniyagala (Kelani Ganga) | 1.02 | 🟢 Normal | 2.323 | 🔺 Rising |
| 2026-12-15 10:05:24 | Deraniyagala (Kelani Ganga) | 1.02 | 🟢 Normal | 2.323 | 🔺 Rising |
| 2026-12-15 10:05:01 | Thaldena (Mahaweli Ganga) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-15 10:04:44 | Dunamale (Aththanagalu Oya) | 2.08 | 🟢 Normal | -0.059 |  |
| 2026-12-15 10:04:41 | Holombuwa (Kelani Ganga) | 1.08 | 🟢 Normal | -0.041 |  |
| 2026-12-15 10:04:12 | Moraketiya (Walawe Ganga) | 3.07 | 🟡 Alert | -0.029 |  |
| 2026-12-15 10:04:08 | Katharagama (Menik Ganga) | 0.09 | 🟢 Normal | 0.000 |  |
| 2026-12-15 10:03:49 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.058 |  |
| 2026-12-15 10:03:48 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | -0.030 |  |
| 2026-12-15 10:03:47 | Baddegama (Gin Ganga) | 2.25 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 10:03:41 | Siyambalanduwa (Heda Oya) | 1.06 | 🟢 Normal | -0.010 |  |
| 2026-12-15 10:03:37 | Rathnapura (Kalu Ganga) | 4.06 | 🟢 Normal | -0.142 |  |
| 2026-12-15 10:03:29 | Pitabeddara (Nilwala Ganga) | 2.42 | 🟢 Normal | -0.934 |  |
| 2026-12-15 10:03:25 | Glencourse (Kelani Ganga) | 11.90 | 🟢 Normal | -0.246 |  |
| 2026-12-15 10:03:08 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-15 10:02:39 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-15 10:02:39 | Weraganthota (Mahaweli Ganga) | -0.38 | 🟢 Normal | 0.130 | 🔺 Rising |
| 2026-12-15 10:02:39 | Manampitiya (Mahaweli Ganga) | 3.27 | 🟡 Alert | 0.041 | 🔺 Rising |
| 2026-12-15 10:02:36 | Hanwella (Kelani Ganga) | 4.00 | 🟢 Normal | -0.030 |  |
| 2026-12-15 10:02:33 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-15 10:02:23 | Thanamalwila (Kirindi Oya) | 1.75 | 🟢 Normal | -0.080 |  |
| 2026-12-15 10:02:18 | Giriulla (Maha Oya) | 3.05 | 🟢 Normal | -0.188 |  |
| 2026-12-15 10:02:18 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 10:02:16 | Magura (Kalu Ganga) | 1.73 | 🟢 Normal | -0.021 |  |
| 2026-12-15 10:02:14 | Nakkala (Kumbukkan Oya) | 1.51 | 🟢 Normal | -0.030 |  |
| 2026-12-15 10:01:58 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.16 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-15 10:01:54 | Galgamuwa (Mee Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-15 10:01:42 | Thanthirimale (Malwathu Oya) | 2.44 | 🟢 Normal | -0.010 |  |
| 2026-12-15 10:01:17 | Panadugama (Nilwala Ganga) | 5.49 | 🟡 Alert | -0.032 |  |
| 2026-12-15 10:01:15 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | -0.040 |  |
| 2026-12-15 10:00:58 | Ellagawa (Kalu Ganga) | 6.90 | 🟢 Normal | 0.112 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 10:02:39 | Manampitiya (Mahaweli Ganga) | 3.27 | 🟡 Alert | 0.041 | 🔺 Rising |
| 2026-12-15 10:04:12 | Moraketiya (Walawe Ganga) | 3.07 | 🟡 Alert | -0.029 |  |
| 2026-12-15 10:01:17 | Panadugama (Nilwala Ganga) | 5.49 | 🟡 Alert | -0.032 |  |
| 2026-12-15 10:05:56 | Deraniyagala (Kelani Ganga) | 1.04 | 🟢 Normal | 2.323 | 🔺 Rising |
| 2026-12-15 10:02:39 | Weraganthota (Mahaweli Ganga) | -0.38 | 🟢 Normal | 0.130 | 🔺 Rising |
| 2026-12-15 10:00:58 | Ellagawa (Kalu Ganga) | 6.90 | 🟢 Normal | 0.112 | 🔺 Rising |
| 2026-12-15 10:01:58 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.16 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-15 10:03:47 | Baddegama (Gin Ganga) | 2.25 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 10:03:08 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-15 10:02:18 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 10:07:04 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.000 |  |
| 2026-12-15 10:01:54 | Galgamuwa (Mee Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-15 10:09:07 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-15 10:04:08 | Katharagama (Menik Ganga) | 0.09 | 🟢 Normal | 0.000 |  |
| 2026-12-15 10:02:33 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-15 10:32:42 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-15 10:10:15 | Moragaswewa (Deduru Oya) | 3.96 | 🟢 Normal | -0.009 |  |
| 2026-12-15 10:05:01 | Thaldena (Mahaweli Ganga) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-15 10:03:41 | Siyambalanduwa (Heda Oya) | 1.06 | 🟢 Normal | -0.010 |  |
| 2026-12-15 10:01:42 | Thanthirimale (Malwathu Oya) | 2.44 | 🟢 Normal | -0.010 |  |
| 2026-12-15 10:02:16 | Magura (Kalu Ganga) | 1.73 | 🟢 Normal | -0.021 |  |
| 2026-12-15 10:05:50 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | -0.029 |  |
| 2026-12-15 10:03:48 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | -0.030 |  |
| 2026-12-15 10:02:14 | Nakkala (Kumbukkan Oya) | 1.51 | 🟢 Normal | -0.030 |  |
| 2026-12-15 10:02:36 | Hanwella (Kelani Ganga) | 4.00 | 🟢 Normal | -0.030 |  |
| 2026-12-15 10:05:27 | Putupaula (Kalu Ganga) | 0.85 | 🟢 Normal | -0.039 |  |
| 2026-12-15 10:01:15 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | -0.040 |  |
| 2026-12-15 10:04:41 | Holombuwa (Kelani Ganga) | 1.08 | 🟢 Normal | -0.041 |  |
| 2026-12-15 10:03:49 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.058 |  |
| 2026-12-15 10:04:44 | Dunamale (Aththanagalu Oya) | 2.08 | 🟢 Normal | -0.059 |  |
| 2026-12-15 10:06:20 | Badalgama (Maha Oya) | 4.43 | 🟢 Normal | -0.061 |  |
| 2026-12-15 10:24:00 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | -0.079 |  |
| 2026-12-15 10:02:23 | Thanamalwila (Kirindi Oya) | 1.75 | 🟢 Normal | -0.080 |  |
| 2026-12-15 10:09:11 | Urawa (Nilwala Ganga) | 1.46 | 🟢 Normal | -0.083 |  |
| 2026-12-15 10:08:54 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | -0.120 |  |
| 2026-12-15 10:03:37 | Rathnapura (Kalu Ganga) | 4.06 | 🟢 Normal | -0.142 |  |
| 2026-12-15 10:02:18 | Giriulla (Maha Oya) | 3.05 | 🟢 Normal | -0.188 |  |
| 2026-12-15 10:03:25 | Glencourse (Kelani Ganga) | 11.90 | 🟢 Normal | -0.246 |  |
| 2026-12-15 10:03:29 | Pitabeddara (Nilwala Ganga) | 2.42 | 🟢 Normal | -0.934 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)