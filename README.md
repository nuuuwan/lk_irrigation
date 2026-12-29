# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_19:20:01-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,992 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **16** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 19:20:01 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | -0.008 |  |
| 2026-12-29 19:14:35 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-29 19:11:34 | Panadugama (Nilwala Ganga) | 3.49 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-29 19:10:06 | Horowpothana (Yan Oya) | 2.46 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-29 19:08:23 | Peradeniya (Mahaweli Ganga) | 2.20 | 🟢 Normal | 0.183 | 🔺 Rising |
| 2026-12-29 19:07:47 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:06:46 | Rathnapura (Kalu Ganga) | 1.45 | 🟢 Normal | -0.039 |  |
| 2026-12-29 19:06:29 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:05:49 | Urawa (Nilwala Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:05:45 | Thaldena (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.519 | 🔺 Rising |
| 2026-12-29 19:05:42 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-29 19:05:34 | Kithulgala (Kelani Ganga) | 1.93 | 🟢 Normal | 0.247 | 🔺 Rising |
| 2026-12-29 19:05:32 | Pitabeddara (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.020 |  |
| 2026-12-29 19:05:31 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 19:05:22 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:05:17 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 19:05:45 | Thaldena (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.519 | 🔺 Rising |
| 2026-12-29 19:03:22 | Deraniyagala (Kelani Ganga) | 0.77 | 🟢 Normal | 0.347 | 🔺 Rising |
| 2026-12-29 19:05:34 | Kithulgala (Kelani Ganga) | 1.93 | 🟢 Normal | 0.247 | 🔺 Rising |
| 2026-12-29 19:08:23 | Peradeniya (Mahaweli Ganga) | 2.20 | 🟢 Normal | 0.183 | 🔺 Rising |
| 2026-12-29 19:11:34 | Panadugama (Nilwala Ganga) | 3.49 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-29 19:00:18 | Magura (Kalu Ganga) | 2.10 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-29 19:14:35 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-29 19:05:42 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-29 19:02:37 | Dunamale (Aththanagalu Oya) | 1.07 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-29 19:05:11 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-29 19:03:16 | Putupaula (Kalu Ganga) | 0.81 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-29 19:03:29 | Ellagawa (Kalu Ganga) | 5.03 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-29 19:04:49 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-29 19:10:06 | Horowpothana (Yan Oya) | 2.46 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-29 19:02:01 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-29 18:01:37 | Galgamuwa (Mee Oya) | 0.84 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-29 19:02:54 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 19:00:43 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 19:05:31 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 19:05:17 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:02:52 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:01:37 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:02:25 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:05:22 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:06:29 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-29 18:07:48 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:05:49 | Urawa (Nilwala Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:07:47 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:02:11 | Kuda Oya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:05:02 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:20:01 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | -0.008 |  |
| 2026-12-29 19:05:32 | Pitabeddara (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.020 |  |
| 2026-12-29 19:04:50 | Manampitiya (Mahaweli Ganga) | 2.05 | 🟢 Normal | -0.028 |  |
| 2026-12-29 19:02:40 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | -0.033 |  |
| 2026-12-29 19:06:46 | Rathnapura (Kalu Ganga) | 1.45 | 🟢 Normal | -0.039 |  |
| 2026-12-29 18:00:13 | Weraganthota (Mahaweli Ganga) | -1.30 | 🟢 Normal | -0.040 |  |
| 2026-12-29 19:02:16 | Siyambalanduwa (Heda Oya) | 1.24 | 🟢 Normal | -0.049 |  |
| 2026-12-29 18:02:20 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.42 | 🟢 Normal | -0.060 |  |
| 2026-12-29 19:00:09 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | -0.063 |  |

## River Water Level Charts by Station

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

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

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)