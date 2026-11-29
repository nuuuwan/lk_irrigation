# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_11:03:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,792 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Dunamale — Alert; 🟡 Panadugama — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **22** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 11:03:37 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:03:29 | Rathnapura (Kalu Ganga) | 3.44 | 🟢 Normal | -0.201 |  |
| 2026-11-29 11:03:08 | Galgamuwa (Mee Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:02:51 | Hanwella (Kelani Ganga) | 2.85 | 🟢 Normal | -0.070 |  |
| 2026-11-29 11:02:48 | Kithulgala (Kelani Ganga) | 1.47 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-11-29 11:02:48 | Thawalama (Gin Ganga) | 2.15 | 🟢 Normal | -0.053 |  |
| 2026-11-29 11:02:40 | Galgamuwa (Mee Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:02:25 | Moraketiya (Walawe Ganga) | 3.10 | 🟡 Alert | -0.671 |  |
| 2026-11-29 11:02:23 | Giriulla (Maha Oya) | 1.88 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:02:18 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:02:16 | Dunamale (Aththanagalu Oya) | 3.33 | 🟡 Alert | -0.053 |  |
| 2026-11-29 11:02:11 | Thaldena (Mahaweli Ganga) | 0.55 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:02:10 | Kuda Oya (Kirindi Oya) | 1.97 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:02:08 | Siyambalanduwa (Heda Oya) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:01:44 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:01:30 | Thanamalwila (Kirindi Oya) | 1.70 | 🟢 Normal | -0.020 |  |
| 2026-11-29 11:01:26 | Manampitiya (Mahaweli Ganga) | 1.85 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-11-29 11:01:21 | Moragaswewa (Deduru Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:00:56 | Ellagawa (Kalu Ganga) | 6.92 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-29 11:00:48 | Weraganthota (Mahaweli Ganga) | -1.92 | 🟢 Normal | -0.060 |  |
| 2026-11-29 11:00:41 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:00:17 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 11:02:16 | Dunamale (Aththanagalu Oya) | 3.33 | 🟡 Alert | -0.053 |  |
| 2026-11-29 10:06:18 | Panadugama (Nilwala Ganga) | 5.32 | 🟡 Alert | -0.060 |  |
| 2026-11-29 11:02:25 | Moraketiya (Walawe Ganga) | 3.10 | 🟡 Alert | -0.671 |  |
| 2026-11-29 11:02:48 | Kithulgala (Kelani Ganga) | 1.47 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-11-29 11:01:26 | Manampitiya (Mahaweli Ganga) | 1.85 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-11-29 11:00:56 | Ellagawa (Kalu Ganga) | 6.92 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-29 10:12:26 | Baddegama (Gin Ganga) | 2.69 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-11-29 10:03:11 | Nakkala (Kumbukkan Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:01:44 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-11-29 10:22:08 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:03:08 | Galgamuwa (Mee Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-11-29 11:03:37 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-11-29 10:03:18 | Padiyathalawa (Maduru Oya) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-11-29 10:03:38 | Katharagama (Menik Ganga) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-11-29 10:07:03 | Peradeniya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-11-29 10:09:46 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-11-29 10:02:28 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.90 | 🟢 Normal | 0.000 |  |
| 2026-11-29 10:15:20 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.008 |  |
| 2026-11-29 09:03:51 | Thanthirimale (Malwathu Oya) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:02:08 | Siyambalanduwa (Heda Oya) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:02:10 | Kuda Oya (Kirindi Oya) | 1.97 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:01:21 | Moragaswewa (Deduru Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:02:23 | Giriulla (Maha Oya) | 1.88 | 🟢 Normal | -0.010 |  |
| 2026-11-29 10:02:28 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:00:41 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | -0.010 |  |
| 2026-11-29 11:02:11 | Thaldena (Mahaweli Ganga) | 0.55 | 🟢 Normal | -0.010 |  |
| 2026-11-29 10:04:26 | Badalgama (Maha Oya) | 3.14 | 🟢 Normal | -0.019 |  |
| 2026-11-29 11:01:30 | Thanamalwila (Kirindi Oya) | 1.70 | 🟢 Normal | -0.020 |  |
| 2026-11-29 11:00:17 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | -0.020 |  |
| 2026-11-29 10:02:32 | Holombuwa (Kelani Ganga) | 0.95 | 🟢 Normal | -0.024 |  |
| 2026-11-29 10:05:27 | Putupaula (Kalu Ganga) | 1.45 | 🟢 Normal | -0.029 |  |
| 2026-11-29 11:02:48 | Thawalama (Gin Ganga) | 2.15 | 🟢 Normal | -0.053 |  |
| 2026-11-29 10:05:17 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.058 |  |
| 2026-11-29 11:00:48 | Weraganthota (Mahaweli Ganga) | -1.92 | 🟢 Normal | -0.060 |  |
| 2026-11-29 11:02:51 | Hanwella (Kelani Ganga) | 2.85 | 🟢 Normal | -0.070 |  |
| 2026-11-29 10:07:30 | Glencourse (Kelani Ganga) | 10.69 | 🟢 Normal | -0.105 |  |
| 2026-11-29 10:05:58 | Pitabeddara (Nilwala Ganga) | 1.60 | 🟢 Normal | -0.145 |  |
| 2026-11-29 10:04:26 | Magura (Kalu Ganga) | 3.03 | 🟢 Normal | -0.161 |  |
| 2026-11-29 11:03:29 | Rathnapura (Kalu Ganga) | 3.44 | 🟢 Normal | -0.201 |  |

## River Water Level Charts by Station

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)