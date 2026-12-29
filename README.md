# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_08:24:55-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,560 measurements** from **39** stations.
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
| 2026-12-29 08:24:55 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:22:21 | Dunamale (Aththanagalu Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:21:41 | Thalgahagoda (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-29 08:15:21 | Peradeniya (Mahaweli Ganga) | 1.75 | 🟢 Normal | -0.035 |  |
| 2026-12-29 08:14:37 | Urawa (Nilwala Ganga) | 0.64 | 🟢 Normal | -0.010 |  |
| 2026-12-29 08:13:57 | Magura (Kalu Ganga) | 2.00 | 🟢 Normal | -0.037 |  |
| 2026-12-29 08:10:19 | Holombuwa (Kelani Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:08:48 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:05:19 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.129 |  |
| 2026-12-29 08:05:08 | Glencourse (Kelani Ganga) | 9.21 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-29 08:05:05 | Siyambalanduwa (Heda Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:05:03 | Galgamuwa (Mee Oya) | 0.58 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-29 08:05:03 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | -0.011 |  |
| 2026-12-29 08:04:49 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:03:47 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:03:43 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 08:03:41 | Hanwella (Kelani Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:03:38 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:03:33 | Panadugama (Nilwala Ganga) | 3.26 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-29 08:03:16 | Putupaula (Kalu Ganga) | 0.83 | 🟢 Normal | -0.071 |  |
| 2026-12-29 08:02:58 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:02:58 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.104 | 🔺 Rising |
| 2026-12-29 08:02:56 | Moragaswewa (Deduru Oya) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-29 08:02:41 | Weraganthota (Mahaweli Ganga) | -1.22 | 🟢 Normal | -0.029 |  |
| 2026-12-29 08:02:40 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:02:29 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:02:28 | Rathnapura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.010 |  |
| 2026-12-29 08:02:26 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | -0.069 |  |
| 2026-12-29 08:02:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.09 | 🟢 Normal | -0.080 |  |
| 2026-12-29 08:02:13 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 08:02:11 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-29 08:02:02 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:02:02 | Thanthirimale (Malwathu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:01:20 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 08:01:14 | Baddegama (Gin Ganga) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:01:07 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:00:52 | Manampitiya (Mahaweli Ganga) | 2.03 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-29 08:00:48 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:00:29 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 08:02:58 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.104 | 🔺 Rising |
| 2026-12-29 08:02:11 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-29 08:00:52 | Manampitiya (Mahaweli Ganga) | 2.03 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-29 08:05:08 | Glencourse (Kelani Ganga) | 9.21 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-29 08:21:41 | Thalgahagoda (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-29 08:05:03 | Galgamuwa (Mee Oya) | 0.58 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-29 08:03:33 | Panadugama (Nilwala Ganga) | 3.26 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-29 08:01:20 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 08:02:13 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 08:03:43 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 08:00:29 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:03:38 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:08:48 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:24:55 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:02:40 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:03:41 | Hanwella (Kelani Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:01:14 | Baddegama (Gin Ganga) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:03:47 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:02:02 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:05:05 | Siyambalanduwa (Heda Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:22:21 | Dunamale (Aththanagalu Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:00:48 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:04:49 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:02:58 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:10:19 | Holombuwa (Kelani Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:02:02 | Thanthirimale (Malwathu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:02:29 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:01:07 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-29 08:02:56 | Moragaswewa (Deduru Oya) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-29 08:02:28 | Rathnapura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.010 |  |
| 2026-12-29 08:14:37 | Urawa (Nilwala Ganga) | 0.64 | 🟢 Normal | -0.010 |  |
| 2026-12-29 08:05:03 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | -0.011 |  |
| 2026-12-29 08:02:41 | Weraganthota (Mahaweli Ganga) | -1.22 | 🟢 Normal | -0.029 |  |
| 2026-12-29 08:15:21 | Peradeniya (Mahaweli Ganga) | 1.75 | 🟢 Normal | -0.035 |  |
| 2026-12-29 08:13:57 | Magura (Kalu Ganga) | 2.00 | 🟢 Normal | -0.037 |  |
| 2026-12-29 08:02:26 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | -0.069 |  |
| 2026-12-29 08:03:16 | Putupaula (Kalu Ganga) | 0.83 | 🟢 Normal | -0.071 |  |
| 2026-12-29 08:02:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.09 | 🟢 Normal | -0.080 |  |
| 2026-12-29 08:05:19 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.129 |  |

## River Water Level Charts by Station

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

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

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)