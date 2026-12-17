# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--17_18:18:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **345,204 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 18:18:37 | Dunamale (Aththanagalu Oya) | 1.82 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:15:43 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:08:49 | Panadugama (Nilwala Ganga) | 3.32 | 🟢 Normal | -0.017 |  |
| 2026-12-17 18:06:31 | Holombuwa (Kelani Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:06:31 | Rathnapura (Kalu Ganga) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:06:24 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:06:20 | Dunamale (Aththanagalu Oya) | 1.82 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:05:53 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | -0.031 |  |
| 2026-12-17 18:05:23 | Peradeniya (Mahaweli Ganga) | 2.75 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-17 18:04:39 | Badalgama (Maha Oya) | 2.78 | 🟢 Normal | -0.010 |  |
| 2026-12-17 18:03:28 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.319 |  |
| 2026-12-17 18:03:22 | Ellagawa (Kalu Ganga) | 5.14 | 🟢 Normal | -0.021 |  |
| 2026-12-17 18:02:59 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:02:48 | Weraganthota (Mahaweli Ganga) | 0.14 | 🟢 Normal | 1.382 | 🔺 Rising |
| 2026-12-17 18:02:45 | Galgamuwa (Mee Oya) | 0.95 | 🟢 Normal | -0.020 |  |
| 2026-12-17 18:02:40 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-17 18:02:30 | Glencourse (Kelani Ganga) | 9.93 | 🟢 Normal | -0.010 |  |
| 2026-12-17 18:02:24 | Hanwella (Kelani Ganga) | 1.77 | 🟢 Normal | -0.030 |  |
| 2026-12-17 18:02:18 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | -0.010 |  |
| 2026-12-17 18:02:16 | Thaldena (Mahaweli Ganga) | 0.75 | 🟢 Normal | -0.010 |  |
| 2026-12-17 18:02:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.28 | 🟢 Normal | -0.060 |  |
| 2026-12-17 18:02:09 | Deraniyagala (Kelani Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:56 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-17 18:01:51 | Nakkala (Kumbukkan Oya) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-17 18:01:45 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:40 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:34 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-17 18:01:34 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | -0.021 |  |
| 2026-12-17 18:01:33 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-17 18:01:33 | Moragaswewa (Deduru Oya) | 1.32 | 🟢 Normal | -0.030 |  |
| 2026-12-17 18:01:30 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:23 | Giriulla (Maha Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:21 | Pitabeddara (Nilwala Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:21 | Manampitiya (Mahaweli Ganga) | 2.48 | 🟢 Normal | -0.051 |  |
| 2026-12-17 18:01:17 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:00:57 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-17 18:00:26 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | -0.031 |  |
| 2026-12-17 18:00:23 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:00:11 | Padiyathalawa (Maduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:00:11 | Putupaula (Kalu Ganga) | 0.67 | 🟢 Normal | 0.042 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 18:02:48 | Weraganthota (Mahaweli Ganga) | 0.14 | 🟢 Normal | 1.382 | 🔺 Rising |
| 2026-12-17 18:05:23 | Peradeniya (Mahaweli Ganga) | 2.75 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-17 18:01:34 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-17 18:00:11 | Putupaula (Kalu Ganga) | 0.67 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-17 18:01:33 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-17 18:00:57 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-17 18:02:40 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-17 18:01:45 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:40 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:23 | Giriulla (Maha Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:21 | Pitabeddara (Nilwala Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:02:09 | Deraniyagala (Kelani Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:00:11 | Padiyathalawa (Maduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:18:37 | Dunamale (Aththanagalu Oya) | 1.82 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:06:31 | Holombuwa (Kelani Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:06:31 | Rathnapura (Kalu Ganga) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:30 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:02:59 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:15:43 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:06:24 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:17 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:51 | Nakkala (Kumbukkan Oya) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-17 18:02:16 | Thaldena (Mahaweli Ganga) | 0.75 | 🟢 Normal | -0.010 |  |
| 2026-12-17 18:01:56 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-17 18:04:39 | Badalgama (Maha Oya) | 2.78 | 🟢 Normal | -0.010 |  |
| 2026-12-17 18:02:30 | Glencourse (Kelani Ganga) | 9.93 | 🟢 Normal | -0.010 |  |
| 2026-12-17 18:02:18 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | -0.010 |  |
| 2026-12-17 18:08:49 | Panadugama (Nilwala Ganga) | 3.32 | 🟢 Normal | -0.017 |  |
| 2026-12-17 18:02:45 | Galgamuwa (Mee Oya) | 0.95 | 🟢 Normal | -0.020 |  |
| 2026-12-17 18:03:22 | Ellagawa (Kalu Ganga) | 5.14 | 🟢 Normal | -0.021 |  |
| 2026-12-17 18:01:34 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | -0.021 |  |
| 2026-12-17 18:01:33 | Moragaswewa (Deduru Oya) | 1.32 | 🟢 Normal | -0.030 |  |
| 2026-12-17 18:02:24 | Hanwella (Kelani Ganga) | 1.77 | 🟢 Normal | -0.030 |  |
| 2026-12-17 18:00:26 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | -0.031 |  |
| 2026-12-17 18:05:53 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | -0.031 |  |
| 2026-12-17 17:00:08 | Thalgahagoda (Nilwala Ganga) | 0.54 | 🟢 Normal | -0.047 |  |
| 2026-12-17 18:01:21 | Manampitiya (Mahaweli Ganga) | 2.48 | 🟢 Normal | -0.051 |  |
| 2026-12-17 18:02:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.28 | 🟢 Normal | -0.060 |  |
| 2026-12-17 18:03:28 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.319 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)