# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--22_10:03:21-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **349,349 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **20** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 10:03:21 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:03:21 | Putupaula (Kalu Ganga) | 0.30 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-22 10:03:11 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | -0.021 |  |
| 2026-12-22 10:03:06 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.030 |  |
| 2026-12-22 10:03:00 | Magura (Kalu Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:34 | Glencourse (Kelani Ganga) | 9.38 | 🟢 Normal | -0.011 |  |
| 2026-12-22 10:02:29 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:29 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:26 | Ellagawa (Kalu Ganga) | 4.54 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:18 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | -0.010 |  |
| 2026-12-22 10:02:14 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:14 | Holombuwa (Kelani Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:12 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:08 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | -0.051 |  |
| 2026-12-22 10:01:38 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:01:36 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:01:17 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-22 10:01:16 | Thanamalwila (Kirindi Oya) | 1.19 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-22 10:00:43 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:00:11 | Nakkala (Kumbukkan Oya) | 1.13 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 10:01:16 | Thanamalwila (Kirindi Oya) | 1.19 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-22 09:02:41 | Peradeniya (Mahaweli Ganga) | 2.05 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-22 10:03:21 | Putupaula (Kalu Ganga) | 0.30 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-22 09:01:15 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-22 09:04:36 | Padiyathalawa (Maduru Oya) | 0.92 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-22 09:06:01 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-22 10:00:11 | Nakkala (Kumbukkan Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-22 09:04:47 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:12 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:01:36 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 09:02:13 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 09:02:08 | Horowpothana (Yan Oya) | 2.12 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:29 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:03:00 | Magura (Kalu Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:01:38 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:29 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:26 | Ellagawa (Kalu Ganga) | 4.54 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:14 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-22 09:02:17 | Siyambalanduwa (Heda Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-22 09:03:39 | Dunamale (Aththanagalu Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 09:05:18 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-22 09:05:37 | Badalgama (Maha Oya) | 2.45 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:02:14 | Holombuwa (Kelani Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-22 09:01:51 | Rathnapura (Kalu Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:03:21 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 09:09:15 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-22 10:00:43 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-22 09:09:06 | Panadugama (Nilwala Ganga) | 3.06 | 🟢 Normal | -0.010 |  |
| 2026-12-22 10:01:17 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-22 10:02:18 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | -0.010 |  |
| 2026-12-22 10:02:34 | Glencourse (Kelani Ganga) | 9.38 | 🟢 Normal | -0.011 |  |
| 2026-12-22 09:03:19 | Manampitiya (Mahaweli Ganga) | 2.15 | 🟢 Normal | -0.020 |  |
| 2026-12-22 09:04:34 | Hanwella (Kelani Ganga) | 1.16 | 🟢 Normal | -0.020 |  |
| 2026-12-22 10:03:11 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | -0.021 |  |
| 2026-12-22 09:04:49 | Baddegama (Gin Ganga) | 1.08 | 🟢 Normal | -0.025 |  |
| 2026-12-22 10:03:06 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.030 |  |
| 2026-12-22 09:02:08 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | -0.032 |  |
| 2026-12-22 10:02:08 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | -0.051 |  |
| 2026-12-22 09:05:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.86 | 🟢 Normal | -0.067 |  |

## River Water Level Charts by Station

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)