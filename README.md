# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--23_12:09:11-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,345 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 12:09:11 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | -0.019 |  |
| 2026-12-23 12:09:06 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:06:31 | Panadugama (Nilwala Ganga) | 3.78 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-23 12:06:00 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:05:46 | Glencourse (Kelani Ganga) | 9.24 | 🟢 Normal | -0.010 |  |
| 2026-12-23 12:05:43 | Padiyathalawa (Maduru Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:05:16 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-23 12:04:39 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | -0.011 |  |
| 2026-12-23 12:04:23 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:03:51 | Hanwella (Kelani Ganga) | 1.00 | 🟢 Normal | -0.020 |  |
| 2026-12-23 12:03:38 | Weraganthota (Mahaweli Ganga) | -1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:03:37 | Baddegama (Gin Ganga) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-23 12:03:25 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.059 |  |
| 2026-12-23 12:03:24 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:03:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:03:18 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:03:14 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:03:06 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:02:57 | Badalgama (Maha Oya) | 2.38 | 🟢 Normal | -0.010 |  |
| 2026-12-23 12:02:37 | Rathnapura (Kalu Ganga) | 0.99 | 🟢 Normal | -0.030 |  |
| 2026-12-23 12:02:34 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:02:33 | Giriulla (Maha Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:02:29 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:02:29 | Putupaula (Kalu Ganga) | 0.33 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-23 12:02:18 | Dunamale (Aththanagalu Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:02:14 | Thaldena (Mahaweli Ganga) | 0.67 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-23 12:02:08 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:02:05 | Moragaswewa (Deduru Oya) | 0.95 | 🟢 Normal | -0.045 |  |
| 2026-12-23 12:01:59 | Ellagawa (Kalu Ganga) | 4.48 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:01:52 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:01:44 | Thanthirimale (Malwathu Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:01:38 | Manampitiya (Mahaweli Ganga) | 1.44 | 🟢 Normal | -0.050 |  |
| 2026-12-23 12:01:32 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:01:16 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:01:09 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-23 12:00:53 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-23 12:00:27 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-23 11:24:39 | Dunamale (Aththanagalu Oya) | 1.35 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 11:06:12 | Magura (Kalu Ganga) | 1.46 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-23 12:01:09 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-23 12:02:29 | Putupaula (Kalu Ganga) | 0.33 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-23 12:06:31 | Panadugama (Nilwala Ganga) | 3.78 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-23 12:02:14 | Thaldena (Mahaweli Ganga) | 0.67 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-23 12:03:38 | Weraganthota (Mahaweli Ganga) | -1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:02:29 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:03:24 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:01:52 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:02:33 | Giriulla (Maha Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:02:08 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:03:06 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:09:06 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:01:59 | Ellagawa (Kalu Ganga) | 4.48 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:05:43 | Padiyathalawa (Maduru Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:01:16 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:02:18 | Dunamale (Aththanagalu Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:03:18 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:04:23 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:01:44 | Thanthirimale (Malwathu Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:01:32 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:06:00 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-23 11:19:29 | Thalgahagoda (Nilwala Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:00:27 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:03:14 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:03:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-23 12:05:46 | Glencourse (Kelani Ganga) | 9.24 | 🟢 Normal | -0.010 |  |
| 2026-12-23 12:03:37 | Baddegama (Gin Ganga) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-23 12:05:16 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-23 12:00:53 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-23 12:02:57 | Badalgama (Maha Oya) | 2.38 | 🟢 Normal | -0.010 |  |
| 2026-12-23 12:04:39 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | -0.011 |  |
| 2026-12-23 12:09:11 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | -0.019 |  |
| 2026-12-23 12:03:51 | Hanwella (Kelani Ganga) | 1.00 | 🟢 Normal | -0.020 |  |
| 2026-12-23 12:02:37 | Rathnapura (Kalu Ganga) | 0.99 | 🟢 Normal | -0.030 |  |
| 2026-12-23 12:02:05 | Moragaswewa (Deduru Oya) | 0.95 | 🟢 Normal | -0.045 |  |
| 2026-12-23 12:01:38 | Manampitiya (Mahaweli Ganga) | 1.44 | 🟢 Normal | -0.050 |  |
| 2026-12-23 11:02:33 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | -0.052 |  |
| 2026-12-23 12:03:25 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.059 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)