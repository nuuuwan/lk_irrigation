# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_06:12:20-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,616 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Panadugama — Alert; 🟡 Dunamale — Alert; 🟡 Kalawellawa (Millakanda) — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 06:12:20 | Weraganthota (Mahaweli Ganga) | -1.83 | 🟢 Normal | -0.026 |  |
| 2026-11-29 06:09:27 | Kuda Oya (Kirindi Oya) | 2.03 | 🟢 Normal | -0.038 |  |
| 2026-11-29 06:09:24 | Padiyathalawa (Maduru Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-11-29 06:09:23 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.082 |  |
| 2026-11-29 06:08:19 | Thanthirimale (Malwathu Oya) | 1.40 | 🟢 Normal | -0.004 |  |
| 2026-11-29 06:08:08 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-11-29 06:07:31 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | -0.019 |  |
| 2026-11-29 06:07:04 | Peradeniya (Mahaweli Ganga) | 2.45 | 🟢 Normal | -0.009 |  |
| 2026-11-29 06:07:00 | Moraketiya (Walawe Ganga) | 3.05 | 🟡 Alert | 0.000 |  |
| 2026-11-29 06:06:41 | Hanwella (Kelani Ganga) | 3.03 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-11-29 06:06:05 | Baddegama (Gin Ganga) | 2.64 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-11-29 06:05:42 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | -0.019 |  |
| 2026-11-29 06:05:36 | Manampitiya (Mahaweli Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-11-29 06:05:30 | Glencourse (Kelani Ganga) | 11.14 | 🟢 Normal | -0.068 |  |
| 2026-11-29 06:05:12 | Dunamale (Aththanagalu Oya) | 3.56 | 🟡 Alert | -0.031 |  |
| 2026-11-29 06:04:51 | Deraniyagala (Kelani Ganga) | 1.03 | 🟢 Normal | -0.046 |  |
| 2026-11-29 06:04:11 | Thaldena (Mahaweli Ganga) | 0.59 | 🟢 Normal | -108.000 |  |
| 2026-11-29 06:04:10 | Thaldena (Mahaweli Ganga) | 0.62 | 🟢 Normal | -108.000 |  |
| 2026-11-29 06:03:57 | Wellawaya (Kirindi Oya) | 1.47 | 🟢 Normal | -0.047 |  |
| 2026-11-29 06:03:56 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | -0.058 |  |
| 2026-11-29 06:03:34 | Panadugama (Nilwala Ganga) | 5.45 | 🟡 Alert | -0.010 |  |
| 2026-11-29 06:03:32 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-11-29 06:03:27 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | -0.090 |  |
| 2026-11-29 06:03:11 | Pitabeddara (Nilwala Ganga) | 1.94 | 🟢 Normal | -0.052 |  |
| 2026-11-29 06:03:07 | Ellagawa (Kalu Ganga) | 6.71 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-11-29 06:03:00 | Thalgahagoda (Nilwala Ganga) | 1.27 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-11-29 06:02:37 | Giriulla (Maha Oya) | 1.93 | 🟢 Normal | -0.020 |  |
| 2026-11-29 06:02:29 | Moragaswewa (Deduru Oya) | 1.30 | 🟢 Normal | -0.080 |  |
| 2026-11-29 06:02:16 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-29 06:02:16 | Siyambalanduwa (Heda Oya) | 0.73 | 🟢 Normal | -0.010 |  |
| 2026-11-29 06:02:07 | Badalgama (Maha Oya) | 3.21 | 🟢 Normal | -0.010 |  |
| 2026-11-29 06:02:06 | Thanamalwila (Kirindi Oya) | 1.80 | 🟢 Normal | -0.020 |  |
| 2026-11-29 06:01:56 | Thawalama (Gin Ganga) | 2.49 | 🟢 Normal | -0.112 |  |
| 2026-11-29 06:01:55 | Nakkala (Kumbukkan Oya) | 0.96 | 🟢 Normal | -0.021 |  |
| 2026-11-29 06:01:35 | Putupaula (Kalu Ganga) | 1.50 | 🟢 Normal | 0.106 | 🔺 Rising |
| 2026-11-29 06:01:28 | Magura (Kalu Ganga) | 3.47 | 🟢 Normal | -0.139 |  |
| 2026-11-29 06:01:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.00 | 🟡 Alert | -0.169 |  |
| 2026-11-29 06:00:16 | Rathnapura (Kalu Ganga) | 4.36 | 🟢 Normal | -0.079 |  |
| 2026-11-29 05:47:01 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.04 | 🟡 Alert | -0.169 |  |
| 2026-11-29 05:36:06 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-29 05:32:50 | Urawa (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.082 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 06:07:00 | Moraketiya (Walawe Ganga) | 3.05 | 🟡 Alert | 0.000 |  |
| 2026-11-29 06:03:34 | Panadugama (Nilwala Ganga) | 5.45 | 🟡 Alert | -0.010 |  |
| 2026-11-29 06:05:12 | Dunamale (Aththanagalu Oya) | 3.56 | 🟡 Alert | -0.031 |  |
| 2026-11-29 06:01:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.00 | 🟡 Alert | -0.169 |  |
| 2026-11-29 06:01:35 | Putupaula (Kalu Ganga) | 1.50 | 🟢 Normal | 0.106 | 🔺 Rising |
| 2026-11-29 06:03:07 | Ellagawa (Kalu Ganga) | 6.71 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-11-29 06:06:41 | Hanwella (Kelani Ganga) | 3.03 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-11-29 06:03:00 | Thalgahagoda (Nilwala Ganga) | 1.27 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-11-29 06:06:05 | Baddegama (Gin Ganga) | 2.64 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-11-29 06:03:32 | Nawalapitiya (Mahaweli Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:07:22 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 06:09:24 | Padiyathalawa (Maduru Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-11-29 06:02:16 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-29 06:08:08 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-11-29 06:05:36 | Manampitiya (Mahaweli Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-11-29 06:08:19 | Thanthirimale (Malwathu Oya) | 1.40 | 🟢 Normal | -0.004 |  |
| 2026-11-29 06:07:04 | Peradeniya (Mahaweli Ganga) | 2.45 | 🟢 Normal | -0.009 |  |
| 2026-11-29 06:02:07 | Badalgama (Maha Oya) | 3.21 | 🟢 Normal | -0.010 |  |
| 2026-11-29 06:02:16 | Siyambalanduwa (Heda Oya) | 0.73 | 🟢 Normal | -0.010 |  |
| 2026-11-29 06:07:31 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | -0.019 |  |
| 2026-11-29 06:05:42 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | -0.019 |  |
| 2026-11-29 06:02:06 | Thanamalwila (Kirindi Oya) | 1.80 | 🟢 Normal | -0.020 |  |
| 2026-11-29 06:02:37 | Giriulla (Maha Oya) | 1.93 | 🟢 Normal | -0.020 |  |
| 2026-11-29 06:01:55 | Nakkala (Kumbukkan Oya) | 0.96 | 🟢 Normal | -0.021 |  |
| 2026-11-29 06:12:20 | Weraganthota (Mahaweli Ganga) | -1.83 | 🟢 Normal | -0.026 |  |
| 2026-11-28 18:03:25 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | -0.029 |  |
| 2026-11-29 06:09:27 | Kuda Oya (Kirindi Oya) | 2.03 | 🟢 Normal | -0.038 |  |
| 2026-11-29 06:04:51 | Deraniyagala (Kelani Ganga) | 1.03 | 🟢 Normal | -0.046 |  |
| 2026-11-29 06:03:57 | Wellawaya (Kirindi Oya) | 1.47 | 🟢 Normal | -0.047 |  |
| 2026-11-29 06:03:11 | Pitabeddara (Nilwala Ganga) | 1.94 | 🟢 Normal | -0.052 |  |
| 2026-11-29 06:03:56 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | -0.058 |  |
| 2026-11-29 06:05:30 | Glencourse (Kelani Ganga) | 11.14 | 🟢 Normal | -0.068 |  |
| 2026-11-29 06:00:16 | Rathnapura (Kalu Ganga) | 4.36 | 🟢 Normal | -0.079 |  |
| 2026-11-29 06:02:29 | Moragaswewa (Deduru Oya) | 1.30 | 🟢 Normal | -0.080 |  |
| 2026-11-29 06:09:23 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.082 |  |
| 2026-11-29 06:03:27 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | -0.090 |  |
| 2026-11-29 06:01:56 | Thawalama (Gin Ganga) | 2.49 | 🟢 Normal | -0.112 |  |
| 2026-11-29 06:01:28 | Magura (Kalu Ganga) | 3.47 | 🟢 Normal | -0.139 |  |
| 2026-11-29 06:04:11 | Thaldena (Mahaweli Ganga) | 0.59 | 🟢 Normal | -108.000 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)