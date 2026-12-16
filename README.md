# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_09:08:35-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,956 measurements** from **39** stations.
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
| 2026-12-16 09:08:35 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:08:31 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.045 |  |
| 2026-12-16 09:07:14 | Magura (Kalu Ganga) | 1.94 | 🟢 Normal | -0.142 |  |
| 2026-12-16 09:06:44 | Peradeniya (Mahaweli Ganga) | 3.30 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:06:10 | Nagalagam Street (Kelani Ganga) | 0.50 | 🟢 Normal | -0.086 |  |
| 2026-12-16 09:05:31 | Deraniyagala (Kelani Ganga) | 0.84 | 🟢 Normal | -0.019 |  |
| 2026-12-16 09:05:31 | Moragaswewa (Deduru Oya) | 2.56 | 🟢 Normal | -0.044 |  |
| 2026-12-16 09:05:23 | Wellawaya (Kirindi Oya) | 0.89 | 🟢 Normal | -0.199 |  |
| 2026-12-16 09:04:58 | Badalgama (Maha Oya) | 3.17 | 🟢 Normal | -0.031 |  |
| 2026-12-16 09:04:53 | Rathnapura (Kalu Ganga) | 2.19 | 🟢 Normal | -0.068 |  |
| 2026-12-16 09:04:41 | Katharagama (Menik Ganga) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:04:37 | Putupaula (Kalu Ganga) | 1.43 | 🟢 Normal | -0.044 |  |
| 2026-12-16 09:04:35 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:04:27 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:04:18 | Glencourse (Kelani Ganga) | 10.64 | 🟢 Normal | -0.094 |  |
| 2026-12-16 09:04:17 | Baddegama (Gin Ganga) | 2.24 | 🟢 Normal | -0.011 |  |
| 2026-12-16 09:04:16 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | -0.024 |  |
| 2026-12-16 09:04:05 | Ellagawa (Kalu Ganga) | 6.58 | 🟢 Normal | -0.069 |  |
| 2026-12-16 09:04:03 | Giriulla (Maha Oya) | 1.98 | 🟢 Normal | -0.062 |  |
| 2026-12-16 09:03:53 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-16 09:03:49 | Hanwella (Kelani Ganga) | 2.85 | 🟢 Normal | -0.059 |  |
| 2026-12-16 09:03:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.90 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-16 09:03:18 | Panadugama (Nilwala Ganga) | 4.41 | 🟢 Normal | -0.041 |  |
| 2026-12-16 09:03:13 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:03:11 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:03:10 | Manampitiya (Mahaweli Ganga) | 2.96 | 🟢 Normal | -0.010 |  |
| 2026-12-16 09:03:09 | Galgamuwa (Mee Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:02:59 | Dunamale (Aththanagalu Oya) | 2.44 | 🟢 Normal | -0.041 |  |
| 2026-12-16 09:02:43 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | -0.070 |  |
| 2026-12-16 09:02:37 | Weraganthota (Mahaweli Ganga) | -1.00 | 🟢 Normal | -0.030 |  |
| 2026-12-16 09:02:20 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.010 |  |
| 2026-12-16 09:02:03 | Moraketiya (Walawe Ganga) | 1.95 | 🟢 Normal | -1.359 |  |
| 2026-12-16 09:01:54 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:01:34 | Thanthirimale (Malwathu Oya) | 2.32 | 🟢 Normal | -0.021 |  |
| 2026-12-16 09:01:33 | Thaldena (Mahaweli Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-16 09:01:24 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-16 09:01:03 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.011 |  |
| 2026-12-16 09:00:51 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:00:06 | Horowpothana (Yan Oya) | 2.37 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 09:03:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.90 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-16 09:00:51 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:03:11 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:03:09 | Galgamuwa (Mee Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:04:27 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:03:13 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:04:41 | Katharagama (Menik Ganga) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:04:35 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:06:44 | Peradeniya (Mahaweli Ganga) | 3.30 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:08:35 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:03:53 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-16 09:02:20 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.010 |  |
| 2026-12-16 09:01:24 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-16 09:03:10 | Manampitiya (Mahaweli Ganga) | 2.96 | 🟢 Normal | -0.010 |  |
| 2026-12-16 09:01:33 | Thaldena (Mahaweli Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-16 09:01:03 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.011 |  |
| 2026-12-16 09:00:06 | Horowpothana (Yan Oya) | 2.37 | 🟢 Normal | -0.011 |  |
| 2026-12-16 09:04:17 | Baddegama (Gin Ganga) | 2.24 | 🟢 Normal | -0.011 |  |
| 2026-12-16 09:05:31 | Deraniyagala (Kelani Ganga) | 0.84 | 🟢 Normal | -0.019 |  |
| 2026-12-16 09:01:34 | Thanthirimale (Malwathu Oya) | 2.32 | 🟢 Normal | -0.021 |  |
| 2026-12-16 09:04:16 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | -0.024 |  |
| 2026-12-16 09:02:37 | Weraganthota (Mahaweli Ganga) | -1.00 | 🟢 Normal | -0.030 |  |
| 2026-12-16 09:04:58 | Badalgama (Maha Oya) | 3.17 | 🟢 Normal | -0.031 |  |
| 2026-12-16 09:03:18 | Panadugama (Nilwala Ganga) | 4.41 | 🟢 Normal | -0.041 |  |
| 2026-12-16 09:02:59 | Dunamale (Aththanagalu Oya) | 2.44 | 🟢 Normal | -0.041 |  |
| 2026-12-16 09:04:37 | Putupaula (Kalu Ganga) | 1.43 | 🟢 Normal | -0.044 |  |
| 2026-12-16 09:05:31 | Moragaswewa (Deduru Oya) | 2.56 | 🟢 Normal | -0.044 |  |
| 2026-12-16 09:08:31 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.045 |  |
| 2026-12-16 08:04:50 | Thawalama (Gin Ganga) | 2.00 | 🟢 Normal | -0.058 |  |
| 2026-12-16 09:03:49 | Hanwella (Kelani Ganga) | 2.85 | 🟢 Normal | -0.059 |  |
| 2026-12-16 09:04:03 | Giriulla (Maha Oya) | 1.98 | 🟢 Normal | -0.062 |  |
| 2026-12-16 09:04:53 | Rathnapura (Kalu Ganga) | 2.19 | 🟢 Normal | -0.068 |  |
| 2026-12-16 09:04:05 | Ellagawa (Kalu Ganga) | 6.58 | 🟢 Normal | -0.069 |  |
| 2026-12-16 09:02:43 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | -0.070 |  |
| 2026-12-16 09:06:10 | Nagalagam Street (Kelani Ganga) | 0.50 | 🟢 Normal | -0.086 |  |
| 2026-12-16 09:04:18 | Glencourse (Kelani Ganga) | 10.64 | 🟢 Normal | -0.094 |  |
| 2026-12-16 09:07:14 | Magura (Kalu Ganga) | 1.94 | 🟢 Normal | -0.142 |  |
| 2026-12-16 09:05:23 | Wellawaya (Kirindi Oya) | 0.89 | 🟢 Normal | -0.199 |  |
| 2026-12-16 09:02:03 | Moraketiya (Walawe Ganga) | 1.95 | 🟢 Normal | -1.359 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)