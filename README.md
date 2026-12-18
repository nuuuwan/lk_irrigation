# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--19_02:23:30-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **346,382 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 02:23:30 | Nagalagam Street (Kelani Ganga) | 0.38 | 🟢 Normal | -0.046 |  |
| 2026-12-19 02:19:19 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:17:28 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-19 02:10:40 | Panadugama (Nilwala Ganga) | 3.09 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:09:31 | Rathnapura (Kalu Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:08:13 | Hanwella (Kelani Ganga) | 1.55 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-19 02:08:12 | Holombuwa (Kelani Ganga) | 0.63 | 🟢 Normal | -0.011 |  |
| 2026-12-19 02:06:55 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:06:00 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:05:39 | Urawa (Nilwala Ganga) | 0.91 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 02:04:33 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:04:10 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:03:58 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:03:58 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:03:38 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | -0.032 |  |
| 2026-12-19 02:03:24 | Dunamale (Aththanagalu Oya) | 1.54 | 🟢 Normal | -0.056 |  |
| 2026-12-19 02:03:09 | Siyambalanduwa (Heda Oya) | 1.00 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 02:02:53 | Badalgama (Maha Oya) | 2.66 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:02:48 | Baddegama (Gin Ganga) | 1.03 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-19 02:02:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.10 | 🟢 Normal | -0.050 |  |
| 2026-12-19 02:02:41 | Nakkala (Kumbukkan Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:02:16 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:02:10 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 02:02:08 | Manampitiya (Mahaweli Ganga) | 2.38 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:02:07 | Manampitiya (Mahaweli Ganga) | 2.38 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:02:05 | Peradeniya (Mahaweli Ganga) | 2.56 | 🟢 Normal | -0.058 |  |
| 2026-12-19 02:01:54 | Ellagawa (Kalu Ganga) | 4.88 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:01:45 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:01:31 | Glencourse (Kelani Ganga) | 9.94 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-19 02:01:24 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 18:01:35 | Weraganthota (Mahaweli Ganga) | -1.08 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-19 02:01:31 | Glencourse (Kelani Ganga) | 9.94 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-19 02:08:13 | Hanwella (Kelani Ganga) | 1.55 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-19 02:17:28 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-19 02:02:48 | Baddegama (Gin Ganga) | 1.03 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-19 02:05:39 | Urawa (Nilwala Ganga) | 0.91 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 02:03:09 | Siyambalanduwa (Heda Oya) | 1.00 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 02:02:10 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 02:04:33 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:02:41 | Nakkala (Kumbukkan Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:01:24 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:02:16 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:06:00 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:03:58 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-19 01:01:05 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-18 18:05:14 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-19 01:04:23 | Magura (Kalu Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-19 00:05:50 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:03:58 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:01:54 | Ellagawa (Kalu Ganga) | 4.88 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:10:40 | Panadugama (Nilwala Ganga) | 3.09 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:06:55 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:19:19 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:02:53 | Badalgama (Maha Oya) | 2.66 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:02:08 | Manampitiya (Mahaweli Ganga) | 2.38 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:09:31 | Rathnapura (Kalu Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:04:10 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-19 00:01:36 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-19 02:01:45 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-19 01:00:12 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-18 18:02:23 | Thanthirimale (Malwathu Oya) | 2.07 | 🟢 Normal | -0.010 |  |
| 2026-12-19 02:08:12 | Holombuwa (Kelani Ganga) | 0.63 | 🟢 Normal | -0.011 |  |
| 2026-12-19 02:03:38 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | -0.032 |  |
| 2026-12-19 01:04:42 | Thalgahagoda (Nilwala Ganga) | 0.57 | 🟢 Normal | -0.033 |  |
| 2026-12-19 00:05:10 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | -0.039 |  |
| 2026-12-19 02:23:30 | Nagalagam Street (Kelani Ganga) | 0.38 | 🟢 Normal | -0.046 |  |
| 2026-12-19 02:02:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.10 | 🟢 Normal | -0.050 |  |
| 2026-12-19 02:03:24 | Dunamale (Aththanagalu Oya) | 1.54 | 🟢 Normal | -0.056 |  |
| 2026-12-19 02:02:05 | Peradeniya (Mahaweli Ganga) | 2.56 | 🟢 Normal | -0.058 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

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

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)