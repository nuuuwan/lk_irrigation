# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_00:10:34-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,804 measurements** from **39** stations.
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
| 2026-12-24 00:10:34 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:09:42 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:08:40 | Siyambalanduwa (Heda Oya) | 0.77 | 🟢 Normal | 2.000 | 🔺 Rising |
| 2026-12-24 00:08:36 | Thawalama (Gin Ganga) | 1.80 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-24 00:08:22 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 2.000 | 🔺 Rising |
| 2026-12-24 00:07:41 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-24 00:07:40 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-24 00:07:30 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:05:35 | Panadugama (Nilwala Ganga) | 3.86 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-24 00:05:06 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:05:05 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:05:03 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:04:56 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:04:55 | Peradeniya (Mahaweli Ganga) | 2.16 | 🟢 Normal | -0.019 |  |
| 2026-12-24 00:04:39 | Badalgama (Maha Oya) | 2.36 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:04:39 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-24 00:04:33 | Thalgahagoda (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:04:29 | Magura (Kalu Ganga) | 3.07 | 🟢 Normal | 0.377 | 🔺 Rising |
| 2026-12-24 00:04:17 | Ellagawa (Kalu Ganga) | 4.60 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-24 00:03:49 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:03:13 | Rathnapura (Kalu Ganga) | 1.36 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 00:03:08 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:02:53 | Pitabeddara (Nilwala Ganga) | 1.62 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-24 00:02:46 | Manampitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:02:45 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:02:41 | Dunamale (Aththanagalu Oya) | 1.00 | 🟢 Normal | -0.036 |  |
| 2026-12-24 00:02:38 | Urawa (Nilwala Ganga) | 0.93 | 🟢 Normal | -0.021 |  |
| 2026-12-24 00:02:18 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-24 00:02:13 | Hanwella (Kelani Ganga) | 0.72 | 🟢 Normal | -0.034 |  |
| 2026-12-24 00:02:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.25 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-24 00:01:53 | Moragaswewa (Deduru Oya) | 0.61 | 🟢 Normal | -0.031 |  |
| 2026-12-24 00:01:48 | Glencourse (Kelani Ganga) | 9.18 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-24 00:01:44 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:01:40 | Padiyathalawa (Maduru Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:01:19 | Nakkala (Kumbukkan Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:01:17 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 00:01:06 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 00:08:40 | Siyambalanduwa (Heda Oya) | 0.77 | 🟢 Normal | 2.000 | 🔺 Rising |
| 2026-12-24 00:04:29 | Magura (Kalu Ganga) | 3.07 | 🟢 Normal | 0.377 | 🔺 Rising |
| 2026-12-24 00:01:48 | Glencourse (Kelani Ganga) | 9.18 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-24 00:07:40 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-24 00:04:39 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-24 00:02:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.25 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-24 00:04:17 | Ellagawa (Kalu Ganga) | 4.60 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-24 00:05:35 | Panadugama (Nilwala Ganga) | 3.86 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-24 00:07:41 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-24 00:08:36 | Thawalama (Gin Ganga) | 1.80 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-24 00:02:53 | Pitabeddara (Nilwala Ganga) | 1.62 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-24 00:01:17 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 00:03:13 | Rathnapura (Kalu Ganga) | 1.36 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 00:03:49 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:04:10 | Weraganthota (Mahaweli Ganga) | -1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:01:06 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:01:19 | Nakkala (Kumbukkan Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:04:56 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-23 23:07:13 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:03:13 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:09:42 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:05:03 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:01:40 | Padiyathalawa (Maduru Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:02:45 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:03:08 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:07:30 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:04:39 | Badalgama (Maha Oya) | 2.36 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:10:34 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:02:46 | Manampitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:04:33 | Thalgahagoda (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:01:44 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:05:06 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 00:02:18 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-24 00:04:55 | Peradeniya (Mahaweli Ganga) | 2.16 | 🟢 Normal | -0.019 |  |
| 2026-12-23 18:03:18 | Thanthirimale (Malwathu Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-24 00:02:38 | Urawa (Nilwala Ganga) | 0.93 | 🟢 Normal | -0.021 |  |
| 2026-12-24 00:01:53 | Moragaswewa (Deduru Oya) | 0.61 | 🟢 Normal | -0.031 |  |
| 2026-12-24 00:02:13 | Hanwella (Kelani Ganga) | 0.72 | 🟢 Normal | -0.034 |  |
| 2026-12-24 00:02:41 | Dunamale (Aththanagalu Oya) | 1.00 | 🟢 Normal | -0.036 |  |

## River Water Level Charts by Station

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)