# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_23:03:10-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,783 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **17** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 23:03:10 | Giriulla (Maha Oya) | 1.86 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-13 23:03:08 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.81 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-13 23:03:04 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-13 23:02:35 | Deraniyagala (Kelani Ganga) | 0.80 | 🟢 Normal | -0.070 |  |
| 2026-12-13 23:02:35 | Hanwella (Kelani Ganga) | 2.01 | 🟢 Normal | 0.129 | 🔺 Rising |
| 2026-12-13 23:02:27 | Siyambalanduwa (Heda Oya) | 1.43 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-13 23:02:27 | Moragaswewa (Deduru Oya) | 4.05 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-13 23:02:26 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 23:02:06 | Moraketiya (Walawe Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-13 23:01:33 | Manampitiya (Mahaweli Ganga) | 3.75 | 🟡 Alert | -0.082 |  |
| 2026-12-13 23:01:31 | Glencourse (Kelani Ganga) | 10.71 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 23:01:30 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-13 23:01:24 | Dunamale (Aththanagalu Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-13 23:01:20 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-13 23:01:12 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-13 23:00:57 | Peradeniya (Mahaweli Ganga) | 3.62 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-13 23:00:15 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | -0.060 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 23:01:33 | Manampitiya (Mahaweli Ganga) | 3.75 | 🟡 Alert | -0.082 |  |
| 2026-12-13 22:16:03 | Rathnapura (Kalu Ganga) | 2.52 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-13 23:02:35 | Hanwella (Kelani Ganga) | 2.01 | 🟢 Normal | 0.129 | 🔺 Rising |
| 2026-12-13 23:00:57 | Peradeniya (Mahaweli Ganga) | 3.62 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-13 23:01:12 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-13 22:05:18 | Magura (Kalu Ganga) | 3.23 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-13 23:03:08 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.81 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-13 18:04:09 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-13 23:02:27 | Moragaswewa (Deduru Oya) | 4.05 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-13 23:03:10 | Giriulla (Maha Oya) | 1.86 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-13 23:02:27 | Siyambalanduwa (Heda Oya) | 1.43 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-13 18:04:03 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-13 23:01:31 | Glencourse (Kelani Ganga) | 10.71 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 22:06:25 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 22:02:54 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 22:16:25 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-13 23:02:26 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 23:01:20 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-13 22:05:25 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 22:05:10 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-13 22:04:13 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-13 23:03:04 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-13 23:02:06 | Moraketiya (Walawe Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-13 23:01:30 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-13 22:05:19 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-13 22:03:53 | Ellagawa (Kalu Ganga) | 5.39 | 🟢 Normal | -0.010 |  |
| 2026-12-13 23:01:24 | Dunamale (Aththanagalu Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-13 22:05:45 | Panadugama (Nilwala Ganga) | 3.30 | 🟢 Normal | -0.019 |  |
| 2026-12-13 22:07:52 | Badalgama (Maha Oya) | 3.05 | 🟢 Normal | -0.019 |  |
| 2026-12-13 22:08:31 | Baddegama (Gin Ganga) | 1.24 | 🟢 Normal | -0.019 |  |
| 2026-12-13 22:08:18 | Thawalama (Gin Ganga) | 1.89 | 🟢 Normal | -0.031 |  |
| 2026-12-13 18:02:28 | Thanthirimale (Malwathu Oya) | 2.60 | 🟢 Normal | -0.040 |  |
| 2026-12-13 21:00:35 | Thalgahagoda (Nilwala Ganga) | 0.67 | 🟢 Normal | -0.050 |  |
| 2026-12-13 22:05:59 | Holombuwa (Kelani Ganga) | 0.95 | 🟢 Normal | -0.052 |  |
| 2026-12-13 23:00:15 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | -0.060 |  |
| 2026-12-13 23:02:35 | Deraniyagala (Kelani Ganga) | 0.80 | 🟢 Normal | -0.070 |  |
| 2026-12-13 22:14:03 | Nawalapitiya (Mahaweli Ganga) | 1.57 | 🟢 Normal | -0.083 |  |
| 2026-12-13 22:02:34 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | -0.086 |  |
| 2026-12-13 22:01:13 | Thaldena (Mahaweli Ganga) | 1.31 | 🟢 Normal | -0.106 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)