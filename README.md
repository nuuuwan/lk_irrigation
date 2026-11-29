# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_14:02:51-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,905 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **20** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 14:02:51 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.197 | 🔺 Rising |
| 2026-11-29 14:02:48 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-29 14:02:47 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:02:46 | Thawalama (Gin Ganga) | 1.96 | 🟢 Normal | -0.043 |  |
| 2026-11-29 14:02:40 | Siyambalanduwa (Heda Oya) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:02:22 | Ellagawa (Kalu Ganga) | 6.93 | 🟢 Normal | -0.020 |  |
| 2026-11-29 14:02:18 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.80 | 🟢 Normal | -0.031 |  |
| 2026-11-29 14:02:04 | Padiyathalawa (Maduru Oya) | 0.51 | 🟢 Normal | -0.011 |  |
| 2026-11-29 14:01:52 | Manampitiya (Mahaweli Ganga) | 1.84 | 🟢 Normal | -0.097 |  |
| 2026-11-29 14:01:34 | Thaldena (Mahaweli Ganga) | 0.54 | 🟢 Normal | -0.010 |  |
| 2026-11-29 14:01:26 | Thanamalwila (Kirindi Oya) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-11-29 14:01:17 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:01:13 | Nakkala (Kumbukkan Oya) | 0.91 | 🟢 Normal | -0.010 |  |
| 2026-11-29 14:01:05 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.133 | 🔺 Rising |
| 2026-11-29 14:00:35 | Weraganthota (Mahaweli Ganga) | -2.32 | 🟢 Normal | -0.150 |  |
| 2026-11-29 14:00:13 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | -0.040 |  |
| 2026-11-29 13:37:00 | Manampitiya (Mahaweli Ganga) | 1.88 | 🟢 Normal | -0.097 |  |
| 2026-11-29 13:31:28 | Thalgahagoda (Nilwala Ganga) | 1.31 | 🟢 Normal | -0.008 |  |
| 2026-11-29 13:18:36 | Moragaswewa (Deduru Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-11-29 13:11:52 | Baddegama (Gin Ganga) | 2.64 | 🟢 Normal | -0.029 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 13:04:45 | Panadugama (Nilwala Ganga) | 5.16 | 🟡 Alert | -0.075 |  |
| 2026-11-29 14:02:51 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.197 | 🔺 Rising |
| 2026-11-29 14:01:05 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.133 | 🔺 Rising |
| 2026-11-29 13:06:16 | Holombuwa (Kelani Ganga) | 0.98 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-11-29 13:02:35 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-11-29 14:02:48 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-29 13:18:36 | Moragaswewa (Deduru Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:01:17 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-11-29 13:10:43 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:02:47 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.000 |  |
| 2026-11-29 14:02:40 | Siyambalanduwa (Heda Oya) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-11-29 13:06:52 | Katharagama (Menik Ganga) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-11-29 13:01:29 | Thanthirimale (Malwathu Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-11-29 13:02:08 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 13:31:28 | Thalgahagoda (Nilwala Ganga) | 1.31 | 🟢 Normal | -0.008 |  |
| 2026-11-29 13:04:18 | Kuda Oya (Kirindi Oya) | 1.95 | 🟢 Normal | -0.010 |  |
| 2026-11-29 13:03:59 | Badalgama (Maha Oya) | 3.11 | 🟢 Normal | -0.010 |  |
| 2026-11-29 14:01:13 | Nakkala (Kumbukkan Oya) | 0.91 | 🟢 Normal | -0.010 |  |
| 2026-11-29 14:01:26 | Thanamalwila (Kirindi Oya) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-11-29 14:01:34 | Thaldena (Mahaweli Ganga) | 0.54 | 🟢 Normal | -0.010 |  |
| 2026-11-29 13:02:58 | Glencourse (Kelani Ganga) | 10.55 | 🟢 Normal | -0.011 |  |
| 2026-11-29 14:02:04 | Padiyathalawa (Maduru Oya) | 0.51 | 🟢 Normal | -0.011 |  |
| 2026-11-29 13:11:16 | Urawa (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.019 |  |
| 2026-11-29 13:04:27 | Galgamuwa (Mee Oya) | 0.30 | 🟢 Normal | -0.019 |  |
| 2026-11-29 13:02:47 | Giriulla (Maha Oya) | 1.84 | 🟢 Normal | -0.020 |  |
| 2026-11-29 14:02:22 | Ellagawa (Kalu Ganga) | 6.93 | 🟢 Normal | -0.020 |  |
| 2026-11-29 13:00:43 | Putupaula (Kalu Ganga) | 1.40 | 🟢 Normal | -0.022 |  |
| 2026-11-29 13:11:52 | Baddegama (Gin Ganga) | 2.64 | 🟢 Normal | -0.029 |  |
| 2026-11-29 14:02:18 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.80 | 🟢 Normal | -0.031 |  |
| 2026-11-29 13:04:10 | Pitabeddara (Nilwala Ganga) | 1.47 | 🟢 Normal | -0.039 |  |
| 2026-11-29 14:00:13 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | -0.040 |  |
| 2026-11-29 14:02:46 | Thawalama (Gin Ganga) | 1.96 | 🟢 Normal | -0.043 |  |
| 2026-11-29 13:02:38 | Hanwella (Kelani Ganga) | 2.71 | 🟢 Normal | -0.071 |  |
| 2026-11-29 13:10:39 | Magura (Kalu Ganga) | 2.81 | 🟢 Normal | -0.079 |  |
| 2026-11-29 14:01:52 | Manampitiya (Mahaweli Ganga) | 1.84 | 🟢 Normal | -0.097 |  |
| 2026-11-29 13:02:18 | Dunamale (Aththanagalu Oya) | 3.18 | 🟢 Normal | -0.100 |  |
| 2026-11-29 14:00:35 | Weraganthota (Mahaweli Ganga) | -2.32 | 🟢 Normal | -0.150 |  |
| 2026-11-29 13:04:32 | Rathnapura (Kalu Ganga) | 3.08 | 🟢 Normal | -0.165 |  |
| 2026-11-29 13:01:25 | Moraketiya (Walawe Ganga) | 2.38 | 🟢 Normal | -0.226 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)