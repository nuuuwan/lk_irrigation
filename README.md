# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_10:34:12-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,858 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 10:34:12 | Panadugama (Nilwala Ganga) | 3.57 | 🟢 Normal | -0.030 |  |
| 2026-12-27 10:21:31 | Thalgahagoda (Nilwala Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-27 10:14:21 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.002 |  |
| 2026-12-27 10:10:45 | Galgamuwa (Mee Oya) | 0.25 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:10:10 | Thaldena (Mahaweli Ganga) | 0.86 | 🟢 Normal | -0.018 |  |
| 2026-12-27 10:09:48 | Magura (Kalu Ganga) | 1.87 | 🟢 Normal | -0.030 |  |
| 2026-12-27 10:09:19 | Thanthirimale (Malwathu Oya) | 1.27 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-27 10:09:11 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:07:21 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:06:43 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:06:30 | Thawalama (Gin Ganga) | 1.68 | 🟢 Normal | -0.019 |  |
| 2026-12-27 10:06:03 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | -0.009 |  |
| 2026-12-27 10:05:52 | Glencourse (Kelani Ganga) | 9.11 | 🟢 Normal | -0.020 |  |
| 2026-12-27 10:05:49 | Katharagama (Menik Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:05:36 | Peradeniya (Mahaweli Ganga) | 1.97 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-27 10:05:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.24 | 🟢 Normal | -0.058 |  |
| 2026-12-27 10:04:51 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:04:42 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:04:42 | Siyambalanduwa (Heda Oya) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-27 10:04:10 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.022 |  |
| 2026-12-27 10:04:03 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 10:03:58 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:03:54 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | -0.010 |  |
| 2026-12-27 10:03:12 | Rathnapura (Kalu Ganga) | 1.71 | 🟢 Normal | -0.066 |  |
| 2026-12-27 10:02:59 | Manampitiya (Mahaweli Ganga) | 3.05 | 🟡 Alert | -0.020 |  |
| 2026-12-27 10:02:41 | Ellagawa (Kalu Ganga) | 5.09 | 🟢 Normal | -0.010 |  |
| 2026-12-27 10:02:29 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:02:28 | Kithulgala (Kelani Ganga) | 1.41 | 🟢 Normal | -0.160 |  |
| 2026-12-27 10:01:47 | Dunamale (Aththanagalu Oya) | 1.42 | 🟢 Normal | -0.030 |  |
| 2026-12-27 10:01:44 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:01:42 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:01:39 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | -0.011 |  |
| 2026-12-27 10:01:29 | Nakkala (Kumbukkan Oya) | 1.44 | 🟢 Normal | -0.010 |  |
| 2026-12-27 10:01:24 | Baddegama (Gin Ganga) | 1.71 | 🟢 Normal | -0.041 |  |
| 2026-12-27 10:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.010 |  |
| 2026-12-27 10:01:12 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.052 |  |
| 2026-12-27 10:01:06 | Weraganthota (Mahaweli Ganga) | -0.92 | 🟢 Normal | 0.108 | 🔺 Rising |
| 2026-12-27 10:00:47 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.063 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 10:02:59 | Manampitiya (Mahaweli Ganga) | 3.05 | 🟡 Alert | -0.020 |  |
| 2026-12-27 10:01:06 | Weraganthota (Mahaweli Ganga) | -0.92 | 🟢 Normal | 0.108 | 🔺 Rising |
| 2026-12-27 10:05:36 | Peradeniya (Mahaweli Ganga) | 1.97 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-27 10:04:03 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 10:09:19 | Thanthirimale (Malwathu Oya) | 1.27 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-27 10:14:21 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.002 |  |
| 2026-12-27 10:01:44 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:01:42 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:02:29 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:10:45 | Galgamuwa (Mee Oya) | 0.25 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:04:51 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:03:58 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:05:49 | Katharagama (Menik Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:06:43 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:07:21 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:04:42 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:09:11 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 10:06:03 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | -0.009 |  |
| 2026-12-27 10:21:31 | Thalgahagoda (Nilwala Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-27 10:04:42 | Siyambalanduwa (Heda Oya) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-27 10:02:41 | Ellagawa (Kalu Ganga) | 5.09 | 🟢 Normal | -0.010 |  |
| 2026-12-27 10:03:54 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | -0.010 |  |
| 2026-12-27 10:01:29 | Nakkala (Kumbukkan Oya) | 1.44 | 🟢 Normal | -0.010 |  |
| 2026-12-27 10:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.010 |  |
| 2026-12-27 10:01:39 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | -0.011 |  |
| 2026-12-27 09:08:25 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | -0.012 |  |
| 2026-12-27 10:10:10 | Thaldena (Mahaweli Ganga) | 0.86 | 🟢 Normal | -0.018 |  |
| 2026-12-27 10:06:30 | Thawalama (Gin Ganga) | 1.68 | 🟢 Normal | -0.019 |  |
| 2026-12-27 10:05:52 | Glencourse (Kelani Ganga) | 9.11 | 🟢 Normal | -0.020 |  |
| 2026-12-27 10:04:10 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.022 |  |
| 2026-12-27 10:34:12 | Panadugama (Nilwala Ganga) | 3.57 | 🟢 Normal | -0.030 |  |
| 2026-12-27 10:01:47 | Dunamale (Aththanagalu Oya) | 1.42 | 🟢 Normal | -0.030 |  |
| 2026-12-27 10:09:48 | Magura (Kalu Ganga) | 1.87 | 🟢 Normal | -0.030 |  |
| 2026-12-27 10:01:24 | Baddegama (Gin Ganga) | 1.71 | 🟢 Normal | -0.041 |  |
| 2026-12-27 10:01:12 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.052 |  |
| 2026-12-27 10:05:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.24 | 🟢 Normal | -0.058 |  |
| 2026-12-27 10:00:47 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.063 |  |
| 2026-12-27 10:03:12 | Rathnapura (Kalu Ganga) | 1.71 | 🟢 Normal | -0.066 |  |
| 2026-12-27 10:02:28 | Kithulgala (Kelani Ganga) | 1.41 | 🟢 Normal | -0.160 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)