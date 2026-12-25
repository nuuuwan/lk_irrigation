# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_06:07:51-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,902 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 06:07:51 | Ellagawa (Kalu Ganga) | 4.65 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-25 06:07:07 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.030 |  |
| 2026-12-25 06:06:58 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.117 |  |
| 2026-12-25 06:06:57 | Siyambalanduwa (Heda Oya) | 3.75 | 🟢 Normal | -0.027 |  |
| 2026-12-25 06:06:42 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:06:28 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:05:54 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 06:05:44 | Rathnapura (Kalu Ganga) | 1.24 | 🟢 Normal | -0.019 |  |
| 2026-12-25 06:05:38 | Peradeniya (Mahaweli Ganga) | 2.36 | 🟢 Normal | 0.244 | 🔺 Rising |
| 2026-12-25 06:05:34 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:05:16 | Nakkala (Kumbukkan Oya) | 2.53 | 🟢 Normal | -0.235 |  |
| 2026-12-25 06:05:16 | Dunamale (Aththanagalu Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:05:03 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:04:36 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-25 06:04:29 | Glencourse (Kelani Ganga) | 9.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 06:04:27 | Thaldena (Mahaweli Ganga) | 1.40 | 🟢 Normal | 0.417 | 🔺 Rising |
| 2026-12-25 06:04:24 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | -0.011 |  |
| 2026-12-25 06:04:19 | Weraganthota (Mahaweli Ganga) | -1.15 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 06:04:11 | Manampitiya (Mahaweli Ganga) | 2.45 | 🟢 Normal | -0.103 |  |
| 2026-12-25 06:03:49 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.059 |  |
| 2026-12-25 06:03:45 | Padiyathalawa (Maduru Oya) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-25 06:02:49 | Nawalapitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-25 06:02:46 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:02:36 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | -0.011 |  |
| 2026-12-25 06:02:36 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:02:36 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:02:34 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 06:02:15 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | -0.050 |  |
| 2026-12-25 06:01:57 | Putupaula (Kalu Ganga) | 0.57 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-25 06:01:52 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | -0.011 |  |
| 2026-12-25 06:01:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.70 | 🟢 Normal | 1.852 | 🔺 Rising |
| 2026-12-25 06:01:48 | Magura (Kalu Ganga) | 2.19 | 🟢 Normal | -0.063 |  |
| 2026-12-25 06:01:46 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:01:30 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:01:16 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:56:40 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.54 | 🟢 Normal | 1.852 | 🔺 Rising |
| 2026-12-25 05:45:29 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.31 | 🟢 Normal | 1.852 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 06:01:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.70 | 🟢 Normal | 1.852 | 🔺 Rising |
| 2026-12-25 06:04:27 | Thaldena (Mahaweli Ganga) | 1.40 | 🟢 Normal | 0.417 | 🔺 Rising |
| 2026-12-25 06:05:38 | Peradeniya (Mahaweli Ganga) | 2.36 | 🟢 Normal | 0.244 | 🔺 Rising |
| 2026-12-25 04:09:14 | Panadugama (Nilwala Ganga) | 3.72 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-25 06:01:57 | Putupaula (Kalu Ganga) | 0.57 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-25 06:02:34 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 18:02:09 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 06:04:36 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-25 06:07:51 | Ellagawa (Kalu Ganga) | 4.65 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-25 06:05:54 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 06:04:19 | Weraganthota (Mahaweli Ganga) | -1.15 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 06:04:29 | Glencourse (Kelani Ganga) | 9.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 18:10:34 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 06:05:03 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:02:36 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:02:46 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:06:28 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:06:42 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:05:16 | Dunamale (Aththanagalu Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:02:36 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:05:34 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:01:30 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:10:14 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:01:46 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:01:16 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-25 06:03:45 | Padiyathalawa (Maduru Oya) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-25 06:02:49 | Nawalapitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-25 06:02:36 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | -0.011 |  |
| 2026-12-25 06:01:52 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | -0.011 |  |
| 2026-12-25 06:04:24 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | -0.011 |  |
| 2026-12-25 06:05:44 | Rathnapura (Kalu Ganga) | 1.24 | 🟢 Normal | -0.019 |  |
| 2026-12-25 06:06:57 | Siyambalanduwa (Heda Oya) | 3.75 | 🟢 Normal | -0.027 |  |
| 2026-12-25 06:07:07 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.030 |  |
| 2026-12-25 06:02:15 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | -0.050 |  |
| 2026-12-25 06:03:49 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.059 |  |
| 2026-12-25 06:01:48 | Magura (Kalu Ganga) | 2.19 | 🟢 Normal | -0.063 |  |
| 2026-12-25 06:04:11 | Manampitiya (Mahaweli Ganga) | 2.45 | 🟢 Normal | -0.103 |  |
| 2026-12-25 06:06:58 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.117 |  |
| 2026-12-25 06:05:16 | Nakkala (Kumbukkan Oya) | 2.53 | 🟢 Normal | -0.235 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)