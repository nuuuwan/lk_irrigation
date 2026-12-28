# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_22:08:04-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,207 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 22:08:04 | Manampitiya (Mahaweli Ganga) | 1.97 | 🟢 Normal | 18.000 | 🔺 Rising |
| 2026-12-28 22:07:18 | Badalgama (Maha Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:06:55 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:05:50 | Baddegama (Gin Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:05:01 | Dunamale (Aththanagalu Oya) | 0.90 | 🟢 Normal | -0.011 |  |
| 2026-12-28 22:04:56 | Katharagama (Menik Ganga) | 0.19 | 🟢 Normal | -0.010 |  |
| 2026-12-28 22:04:45 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | -0.020 |  |
| 2026-12-28 22:04:34 | Hanwella (Kelani Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:04:31 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:04:31 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.064 |  |
| 2026-12-28 22:04:30 | Padiyathalawa (Maduru Oya) | 1.23 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-28 22:03:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.58 | 🟢 Normal | -0.035 |  |
| 2026-12-28 22:03:40 | Urawa (Nilwala Ganga) | 0.68 | 🟢 Normal | -0.011 |  |
| 2026-12-28 22:03:40 | Panadugama (Nilwala Ganga) | 2.99 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-28 22:03:23 | Putupaula (Kalu Ganga) | 0.95 | 🟢 Normal | -0.041 |  |
| 2026-12-28 22:03:19 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | -0.020 |  |
| 2026-12-28 22:03:16 | Giriulla (Maha Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:03:11 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:02:51 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-28 22:02:39 | Magura (Kalu Ganga) | 2.24 | 🟢 Normal | -0.019 |  |
| 2026-12-28 22:02:35 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:02:18 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:02:11 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:01:55 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 22:01:41 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-28 22:01:30 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-28 22:01:30 | Manampitiya (Mahaweli Ganga) | 0.00 | 🟢 Normal | 18.000 | 🔺 Rising |
| 2026-12-28 22:01:24 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | -0.030 |  |
| 2026-12-28 22:01:20 | Moragaswewa (Deduru Oya) | 0.72 | 🟢 Normal | -0.021 |  |
| 2026-12-28 22:01:18 | Ellagawa (Kalu Ganga) | 5.32 | 🟢 Normal | -0.025 |  |
| 2026-12-28 22:01:09 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:00:59 | Peradeniya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-28 22:00:51 | Thaldena (Mahaweli Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:00:51 | Glencourse (Kelani Ganga) | 9.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:00:26 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 22:08:04 | Manampitiya (Mahaweli Ganga) | 1.97 | 🟢 Normal | 18.000 | 🔺 Rising |
| 2026-12-28 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.23 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-28 22:04:30 | Padiyathalawa (Maduru Oya) | 1.23 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-28 22:02:51 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-28 22:01:41 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-28 22:01:30 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-28 22:00:59 | Peradeniya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-28 22:03:40 | Panadugama (Nilwala Ganga) | 2.99 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-28 22:01:55 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 22:01:09 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:00:26 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:03:16 | Giriulla (Maha Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:06:55 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:03:11 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:04:34 | Hanwella (Kelani Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:05:50 | Baddegama (Gin Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:00:51 | Glencourse (Kelani Ganga) | 9.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:02:11 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:00:51 | Thaldena (Mahaweli Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:07:18 | Badalgama (Maha Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:02:35 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-28 17:01:00 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:02:18 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:04:31 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-28 21:06:11 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-28 22:04:56 | Katharagama (Menik Ganga) | 0.19 | 🟢 Normal | -0.010 |  |
| 2026-12-28 18:05:56 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.010 |  |
| 2026-12-28 22:03:40 | Urawa (Nilwala Ganga) | 0.68 | 🟢 Normal | -0.011 |  |
| 2026-12-28 22:05:01 | Dunamale (Aththanagalu Oya) | 0.90 | 🟢 Normal | -0.011 |  |
| 2026-12-28 22:02:39 | Magura (Kalu Ganga) | 2.24 | 🟢 Normal | -0.019 |  |
| 2026-12-28 21:03:15 | Rathnapura (Kalu Ganga) | 1.45 | 🟢 Normal | -0.019 |  |
| 2026-12-28 22:04:45 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | -0.020 |  |
| 2026-12-28 22:03:19 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | -0.020 |  |
| 2026-12-28 22:01:20 | Moragaswewa (Deduru Oya) | 0.72 | 🟢 Normal | -0.021 |  |
| 2026-12-28 22:01:18 | Ellagawa (Kalu Ganga) | 5.32 | 🟢 Normal | -0.025 |  |
| 2026-12-28 22:01:24 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | -0.030 |  |
| 2026-12-28 22:03:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.58 | 🟢 Normal | -0.035 |  |
| 2026-12-28 22:03:23 | Putupaula (Kalu Ganga) | 0.95 | 🟢 Normal | -0.041 |  |
| 2026-12-28 22:04:31 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.064 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)