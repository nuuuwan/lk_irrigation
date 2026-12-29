# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_09:10:31-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,599 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 09:10:31 | Urawa (Nilwala Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:09:25 | Galgamuwa (Mee Oya) | 0.60 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-29 09:09:20 | Magura (Kalu Ganga) | 1.96 | 🟢 Normal | -0.043 |  |
| 2026-12-29 09:09:05 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-29 09:08:07 | Holombuwa (Kelani Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:07:38 | Hanwella (Kelani Ganga) | 0.96 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-29 09:07:11 | Rathnapura (Kalu Ganga) | 1.62 | 🟢 Normal | -0.046 |  |
| 2026-12-29 09:06:23 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:06:09 | Glencourse (Kelani Ganga) | 9.27 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-29 09:05:33 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:05:23 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.122 |  |
| 2026-12-29 09:05:06 | Horowpothana (Yan Oya) | 2.23 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-29 09:04:49 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:04:38 | Manampitiya (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-29 09:04:36 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:04:36 | Dunamale (Aththanagalu Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:04:16 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-29 09:04:16 | Baddegama (Gin Ganga) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:04:08 | Panadugama (Nilwala Ganga) | 3.24 | 🟢 Normal | -0.020 |  |
| 2026-12-29 09:03:53 | Pitabeddara (Nilwala Ganga) | 1.07 | 🟢 Normal | -0.059 |  |
| 2026-12-29 09:03:45 | Thaldena (Mahaweli Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-29 09:03:38 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:03:30 | Moragaswewa (Deduru Oya) | 0.58 | 🟢 Normal | -0.020 |  |
| 2026-12-29 09:02:53 | Peradeniya (Mahaweli Ganga) | 1.70 | 🟢 Normal | -0.063 |  |
| 2026-12-29 09:02:49 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:02:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.04 | 🟢 Normal | -0.050 |  |
| 2026-12-29 09:02:43 | Thawalama (Gin Ganga) | 1.56 | 🟢 Normal | -0.021 |  |
| 2026-12-29 09:02:35 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-29 09:02:32 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:02:11 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | -0.090 |  |
| 2026-12-29 09:02:08 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-29 09:02:07 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:01:58 | Nawalapitiya (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-29 09:01:45 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:01:38 | Thanthirimale (Malwathu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:00:51 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | -0.083 |  |
| 2026-12-29 09:00:49 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:00:41 | Siyambalanduwa (Heda Oya) | 1.09 | 🟢 Normal | -0.011 |  |
| 2026-12-29 09:00:24 | Weraganthota (Mahaweli Ganga) | -1.22 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 09:04:38 | Manampitiya (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-29 09:06:09 | Glencourse (Kelani Ganga) | 9.27 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-29 09:02:08 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-29 09:02:35 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-29 09:09:25 | Galgamuwa (Mee Oya) | 0.60 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-29 09:05:06 | Horowpothana (Yan Oya) | 2.23 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-29 09:09:05 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-29 09:07:38 | Hanwella (Kelani Ganga) | 0.96 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-29 09:00:24 | Weraganthota (Mahaweli Ganga) | -1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:02:07 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:00:49 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:04:49 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:04:36 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:06:23 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:04:16 | Baddegama (Gin Ganga) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:02:49 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:04:36 | Dunamale (Aththanagalu Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:03:38 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:02:32 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:08:07 | Holombuwa (Kelani Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:01:38 | Thanthirimale (Malwathu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:10:31 | Urawa (Nilwala Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:05:33 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:01:45 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-29 09:03:45 | Thaldena (Mahaweli Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-29 09:04:16 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-29 09:01:58 | Nawalapitiya (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-29 09:00:41 | Siyambalanduwa (Heda Oya) | 1.09 | 🟢 Normal | -0.011 |  |
| 2026-12-29 09:04:08 | Panadugama (Nilwala Ganga) | 3.24 | 🟢 Normal | -0.020 |  |
| 2026-12-29 09:03:30 | Moragaswewa (Deduru Oya) | 0.58 | 🟢 Normal | -0.020 |  |
| 2026-12-29 09:02:43 | Thawalama (Gin Ganga) | 1.56 | 🟢 Normal | -0.021 |  |
| 2026-12-29 09:09:20 | Magura (Kalu Ganga) | 1.96 | 🟢 Normal | -0.043 |  |
| 2026-12-29 09:07:11 | Rathnapura (Kalu Ganga) | 1.62 | 🟢 Normal | -0.046 |  |
| 2026-12-29 09:02:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.04 | 🟢 Normal | -0.050 |  |
| 2026-12-29 09:03:53 | Pitabeddara (Nilwala Ganga) | 1.07 | 🟢 Normal | -0.059 |  |
| 2026-12-29 09:02:53 | Peradeniya (Mahaweli Ganga) | 1.70 | 🟢 Normal | -0.063 |  |
| 2026-12-29 09:00:51 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | -0.083 |  |
| 2026-12-29 09:02:11 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | -0.090 |  |
| 2026-12-29 09:05:23 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.122 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)