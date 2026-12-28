# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_05:02:54-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,422 measurements** from **39** stations.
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
| 2026-12-29 05:02:54 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-29 05:02:45 | Urawa (Nilwala Ganga) | 0.66 | 🟢 Normal | -0.010 |  |
| 2026-12-29 05:02:38 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.053 |  |
| 2026-12-29 05:02:12 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-29 05:02:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.32 | 🟢 Normal | -0.078 |  |
| 2026-12-29 05:01:48 | Dunamale (Aththanagalu Oya) | 0.86 | 🟢 Normal | -0.011 |  |
| 2026-12-29 05:01:47 | Thaldena (Mahaweli Ganga) | 0.89 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-29 05:01:41 | Ellagawa (Kalu Ganga) | 5.13 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-29 05:01:31 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.011 |  |
| 2026-12-29 05:01:11 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-29 05:00:41 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-29 05:00:39 | Moragaswewa (Deduru Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-29 05:00:35 | Glencourse (Kelani Ganga) | 9.20 | 🟢 Normal | -0.033 |  |
| 2026-12-29 05:00:20 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | -36.000 |  |
| 2026-12-29 05:00:19 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | -36.000 |  |
| 2026-12-29 04:33:38 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | -0.008 |  |
| 2026-12-29 04:33:34 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-29 04:27:42 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 04:01:41 | Manampitiya (Mahaweli Ganga) | 1.92 | 🟢 Normal | 0.683 | 🔺 Rising |
| 2026-12-29 04:10:02 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.149 | 🔺 Rising |
| 2026-12-29 05:01:47 | Thaldena (Mahaweli Ganga) | 0.89 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-28 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.23 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-29 04:06:22 | Rathnapura (Kalu Ganga) | 1.58 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-29 04:02:00 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-29 04:04:51 | Putupaula (Kalu Ganga) | 0.85 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-29 05:00:41 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-29 03:09:18 | Panadugama (Nilwala Ganga) | 3.15 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-29 04:09:34 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-29 05:01:41 | Ellagawa (Kalu Ganga) | 5.13 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-29 03:11:09 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-29 03:02:59 | Padiyathalawa (Maduru Oya) | 1.28 | 🟢 Normal | 0.005 |  |
| 2026-12-29 04:00:51 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-29 05:02:12 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-29 05:00:39 | Moragaswewa (Deduru Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:00:31 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:27:42 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-29 05:02:54 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-29 05:01:11 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:06:37 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:15:21 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:12:45 | Katharagama (Menik Ganga) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:05:28 | Badalgama (Maha Oya) | 2.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 17:01:00 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:11:23 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-29 04:33:38 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | -0.008 |  |
| 2026-12-29 04:13:04 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | -0.009 |  |
| 2026-12-28 18:05:56 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.010 |  |
| 2026-12-29 05:02:45 | Urawa (Nilwala Ganga) | 0.66 | 🟢 Normal | -0.010 |  |
| 2026-12-29 05:01:31 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.011 |  |
| 2026-12-29 05:01:48 | Dunamale (Aththanagalu Oya) | 0.86 | 🟢 Normal | -0.011 |  |
| 2026-12-29 04:03:23 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | -0.019 |  |
| 2026-12-29 04:16:00 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | -0.022 |  |
| 2026-12-29 05:00:35 | Glencourse (Kelani Ganga) | 9.20 | 🟢 Normal | -0.033 |  |
| 2026-12-29 04:03:40 | Magura (Kalu Ganga) | 2.13 | 🟢 Normal | -0.036 |  |
| 2026-12-29 05:02:38 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.053 |  |
| 2026-12-29 05:02:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.32 | 🟢 Normal | -0.078 |  |
| 2026-12-29 05:00:20 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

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

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)