# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_08:02:53-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,962 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **18** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 08:02:53 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-25 08:02:50 | Peradeniya (Mahaweli Ganga) | 2.55 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-25 08:02:50 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-25 08:02:37 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-25 08:02:29 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-25 08:02:12 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-25 08:02:06 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | -0.110 |  |
| 2026-12-25 08:01:59 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 08:01:30 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 08:01:11 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-25 08:01:09 | Manampitiya (Mahaweli Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 08:01:01 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 08:00:47 | Siyambalanduwa (Heda Oya) | 3.64 | 🟢 Normal | -0.240 |  |
| 2026-12-25 08:00:17 | Weraganthota (Mahaweli Ganga) | 0.12 | 🟢 Normal | 0.541 | 🔺 Rising |
| 2026-12-25 08:00:10 | Nakkala (Kumbukkan Oya) | 2.22 | 🟢 Normal | -0.164 |  |
| 2026-12-25 07:37:24 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-25 07:32:18 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.75 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-25 07:23:46 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 07:06:09 | Thaldena (Mahaweli Ganga) | 2.08 | 🟢 Normal | 0.661 | 🔺 Rising |
| 2026-12-25 08:00:17 | Weraganthota (Mahaweli Ganga) | 0.12 | 🟢 Normal | 0.541 | 🔺 Rising |
| 2026-12-25 07:00:11 | Thalgahagoda (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.189 | 🔺 Rising |
| 2026-12-25 07:13:17 | Panadugama (Nilwala Ganga) | 3.85 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-25 08:02:50 | Peradeniya (Mahaweli Ganga) | 2.55 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-25 07:00:39 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-25 07:32:18 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.75 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-25 07:03:03 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-25 07:01:58 | Wellawaya (Kirindi Oya) | 1.37 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 08:02:50 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-25 07:02:30 | Hanwella (Kelani Ganga) | 0.88 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-25 08:02:12 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-25 08:02:53 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-25 08:01:59 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 08:02:29 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-25 08:02:37 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-25 07:04:01 | Ellagawa (Kalu Ganga) | 4.65 | 🟢 Normal | 0.000 |  |
| 2026-12-25 07:04:15 | Padiyathalawa (Maduru Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-25 07:08:27 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-25 07:08:48 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 08:01:09 | Manampitiya (Mahaweli Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 08:01:01 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 08:01:30 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 08:01:11 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-25 07:09:51 | Giriulla (Maha Oya) | 1.24 | 🟢 Normal | -0.009 |  |
| 2026-12-25 07:10:40 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | -0.009 |  |
| 2026-12-25 07:09:19 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | -0.009 |  |
| 2026-12-25 07:07:48 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-25 07:07:01 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | -0.012 |  |
| 2026-12-25 07:15:05 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | -0.017 |  |
| 2026-12-25 07:04:29 | Baddegama (Gin Ganga) | 2.16 | 🟢 Normal | -0.021 |  |
| 2026-12-25 07:03:32 | Glencourse (Kelani Ganga) | 9.17 | 🟢 Normal | -0.030 |  |
| 2026-12-25 07:00:17 | Rathnapura (Kalu Ganga) | 1.21 | 🟢 Normal | -0.033 |  |
| 2026-12-25 07:00:47 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.034 |  |
| 2026-12-25 07:07:02 | Magura (Kalu Ganga) | 2.13 | 🟢 Normal | -0.055 |  |
| 2026-12-25 07:02:33 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | -0.070 |  |
| 2026-12-25 08:02:06 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | -0.110 |  |
| 2026-12-25 08:00:10 | Nakkala (Kumbukkan Oya) | 2.22 | 🟢 Normal | -0.164 |  |
| 2026-12-25 08:00:47 | Siyambalanduwa (Heda Oya) | 3.64 | 🟢 Normal | -0.240 |  |

## River Water Level Charts by Station

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)