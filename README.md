# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_13:28:47-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,248 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Kalawellawa (Millakanda) — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 13:28:47 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:13:58 | Baddegama (Gin Ganga) | 2.70 | 🟢 Normal | -0.035 |  |
| 2026-12-05 13:12:34 | Dunamale (Aththanagalu Oya) | 2.04 | 🟢 Normal | -0.034 |  |
| 2026-12-05 13:11:42 | Peradeniya (Mahaweli Ganga) | 2.63 | 🟢 Normal | -0.019 |  |
| 2026-12-05 13:10:39 | Rathnapura (Kalu Ganga) | 1.54 | 🟢 Normal | -0.029 |  |
| 2026-12-05 13:09:59 | Magura (Kalu Ganga) | 3.11 | 🟢 Normal | -0.164 |  |
| 2026-12-05 13:06:44 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-05 13:05:34 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:05:15 | Panadugama (Nilwala Ganga) | 4.66 | 🟢 Normal | -0.030 |  |
| 2026-12-05 13:05:03 | Badalgama (Maha Oya) | 2.76 | 🟢 Normal | -0.010 |  |
| 2026-12-05 13:04:31 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | -0.103 |  |
| 2026-12-05 13:04:30 | Glencourse (Kelani Ganga) | 9.95 | 🟢 Normal | -0.020 |  |
| 2026-12-05 13:04:22 | Moragaswewa (Deduru Oya) | 2.45 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:04:19 | Nagalagam Street (Kelani Ganga) | 0.56 | 🟢 Normal | -0.046 |  |
| 2026-12-05 13:04:18 | Siyambalanduwa (Heda Oya) | 1.00 | 🟢 Normal | -0.019 |  |
| 2026-12-05 13:04:15 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:04:02 | Putupaula (Kalu Ganga) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:03:59 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:03:50 | Galgamuwa (Mee Oya) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:03:29 | Manampitiya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.123 | 🔺 Rising |
| 2026-12-05 13:03:28 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.040 |  |
| 2026-12-05 13:03:19 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:02:52 | Thawalama (Gin Ganga) | 2.23 | 🟢 Normal | -0.020 |  |
| 2026-12-05 13:02:48 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.03 | 🟡 Alert | -0.030 |  |
| 2026-12-05 13:02:35 | Hanwella (Kelani Ganga) | 1.79 | 🟢 Normal | -0.010 |  |
| 2026-12-05 13:02:30 | Ellagawa (Kalu Ganga) | 5.41 | 🟢 Normal | -0.030 |  |
| 2026-12-05 13:02:26 | Pitabeddara (Nilwala Ganga) | 1.44 | 🟢 Normal | -0.020 |  |
| 2026-12-05 13:02:20 | Thalgahagoda (Nilwala Ganga) | 1.52 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-05 13:02:17 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-05 13:02:14 | Weraganthota (Mahaweli Ganga) | -0.80 | 🟢 Normal | 0.134 | 🔺 Rising |
| 2026-12-05 13:01:57 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-05 13:01:46 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:01:45 | Kithulgala (Kelani Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:01:41 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:01:35 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:01:33 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-05 13:01:10 | Thanthirimale (Malwathu Oya) | 1.74 | 🟢 Normal | -0.031 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 13:02:20 | Thalgahagoda (Nilwala Ganga) | 1.52 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-05 13:02:48 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.03 | 🟡 Alert | -0.030 |  |
| 2026-12-05 13:02:14 | Weraganthota (Mahaweli Ganga) | -0.80 | 🟢 Normal | 0.134 | 🔺 Rising |
| 2026-12-05 13:03:29 | Manampitiya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.123 | 🔺 Rising |
| 2026-12-05 13:02:17 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-05 13:06:44 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-05 13:01:45 | Kithulgala (Kelani Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:01:46 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:04:22 | Moragaswewa (Deduru Oya) | 2.45 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:01:35 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:01:41 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:03:59 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:03:50 | Galgamuwa (Mee Oya) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:03:19 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 12:01:34 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:04:15 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:04:02 | Putupaula (Kalu Ganga) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:28:47 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:05:34 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-05 13:05:03 | Badalgama (Maha Oya) | 2.76 | 🟢 Normal | -0.010 |  |
| 2026-12-05 13:02:35 | Hanwella (Kelani Ganga) | 1.79 | 🟢 Normal | -0.010 |  |
| 2026-12-05 13:01:57 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-05 13:01:33 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-05 13:11:42 | Peradeniya (Mahaweli Ganga) | 2.63 | 🟢 Normal | -0.019 |  |
| 2026-12-05 13:04:18 | Siyambalanduwa (Heda Oya) | 1.00 | 🟢 Normal | -0.019 |  |
| 2026-12-05 13:04:30 | Glencourse (Kelani Ganga) | 9.95 | 🟢 Normal | -0.020 |  |
| 2026-12-05 13:02:26 | Pitabeddara (Nilwala Ganga) | 1.44 | 🟢 Normal | -0.020 |  |
| 2026-12-05 13:02:52 | Thawalama (Gin Ganga) | 2.23 | 🟢 Normal | -0.020 |  |
| 2026-12-05 12:00:53 | Horowpothana (Yan Oya) | 3.12 | 🟢 Normal | -0.023 |  |
| 2026-12-05 13:10:39 | Rathnapura (Kalu Ganga) | 1.54 | 🟢 Normal | -0.029 |  |
| 2026-12-05 13:02:30 | Ellagawa (Kalu Ganga) | 5.41 | 🟢 Normal | -0.030 |  |
| 2026-12-05 13:05:15 | Panadugama (Nilwala Ganga) | 4.66 | 🟢 Normal | -0.030 |  |
| 2026-12-05 13:01:10 | Thanthirimale (Malwathu Oya) | 1.74 | 🟢 Normal | -0.031 |  |
| 2026-12-05 13:12:34 | Dunamale (Aththanagalu Oya) | 2.04 | 🟢 Normal | -0.034 |  |
| 2026-12-05 13:13:58 | Baddegama (Gin Ganga) | 2.70 | 🟢 Normal | -0.035 |  |
| 2026-12-05 13:03:28 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.040 |  |
| 2026-12-05 13:04:19 | Nagalagam Street (Kelani Ganga) | 0.56 | 🟢 Normal | -0.046 |  |
| 2026-12-05 13:04:31 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | -0.103 |  |
| 2026-12-05 13:09:59 | Magura (Kalu Ganga) | 3.11 | 🟢 Normal | -0.164 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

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

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)