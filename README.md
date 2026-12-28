# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_19:21:44-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,096 measurements** from **39** stations.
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
| 2026-12-28 19:21:44 | Peradeniya (Mahaweli Ganga) | 1.68 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-28 19:21:17 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-28 19:17:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.72 | 🟢 Normal | -0.062 |  |
| 2026-12-28 19:10:59 | Kithulgala (Kelani Ganga) | 1.99 | 🟢 Normal | 0.124 | 🔺 Rising |
| 2026-12-28 19:10:23 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:08:02 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-28 19:07:17 | Moragaswewa (Deduru Oya) | 0.79 | 🟢 Normal | -0.018 |  |
| 2026-12-28 19:07:14 | Urawa (Nilwala Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:06:48 | Hanwella (Kelani Ganga) | 0.91 | 🟢 Normal | -0.028 |  |
| 2026-12-28 19:06:00 | Badalgama (Maha Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:05:53 | Dunamale (Aththanagalu Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:05:52 | Dunamale (Aththanagalu Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:05:27 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.062 |  |
| 2026-12-28 19:05:27 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:05:14 | Giriulla (Maha Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:05:00 | Thaldena (Mahaweli Ganga) | 0.91 | 🟢 Normal | -0.021 |  |
| 2026-12-28 19:04:50 | Magura (Kalu Ganga) | 2.30 | 🟢 Normal | -0.011 |  |
| 2026-12-28 19:04:48 | Rathnapura (Kalu Ganga) | 1.48 | 🟢 Normal | -0.030 |  |
| 2026-12-28 19:04:29 | Baddegama (Gin Ganga) | 1.49 | 🟢 Normal | -0.030 |  |
| 2026-12-28 19:04:14 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | -0.030 |  |
| 2026-12-28 19:04:13 | Panadugama (Nilwala Ganga) | 2.96 | 🟢 Normal | 0.730 | 🔺 Rising |
| 2026-12-28 19:03:55 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:03:45 | Putupaula (Kalu Ganga) | 1.07 | 🟢 Normal | -0.029 |  |
| 2026-12-28 19:03:37 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:02:55 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-28 19:02:37 | Padiyathalawa (Maduru Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:02:14 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:02:05 | Siyambalanduwa (Heda Oya) | 1.32 | 🟢 Normal | 0.125 | 🔺 Rising |
| 2026-12-28 19:01:53 | Ellagawa (Kalu Ganga) | 5.41 | 🟢 Normal | -0.061 |  |
| 2026-12-28 19:01:48 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-28 19:01:43 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-28 19:01:33 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-12-28 19:01:33 | Kuda Oya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:01:33 | Glencourse (Kelani Ganga) | 9.20 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-28 19:00:32 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 19:04:13 | Panadugama (Nilwala Ganga) | 2.96 | 🟢 Normal | 0.730 | 🔺 Rising |
| 2026-12-28 19:02:05 | Siyambalanduwa (Heda Oya) | 1.32 | 🟢 Normal | 0.125 | 🔺 Rising |
| 2026-12-28 19:10:59 | Kithulgala (Kelani Ganga) | 1.99 | 🟢 Normal | 0.124 | 🔺 Rising |
| 2026-12-28 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.23 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-28 19:21:17 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-28 19:08:02 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-28 19:01:33 | Glencourse (Kelani Ganga) | 9.20 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-28 19:01:48 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-28 19:01:43 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-28 19:21:44 | Peradeniya (Mahaweli Ganga) | 1.68 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-28 19:02:55 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-28 19:00:32 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:02:14 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:05:14 | Giriulla (Maha Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:00:44 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:02:37 | Padiyathalawa (Maduru Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:03:37 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:05:53 | Dunamale (Aththanagalu Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:03:55 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:06:00 | Badalgama (Maha Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:05:27 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 18:03:41 | Manampitiya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-28 17:01:00 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:07:14 | Urawa (Nilwala Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:01:33 | Kuda Oya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:10:23 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-28 19:01:33 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-12-28 18:05:56 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.010 |  |
| 2026-12-28 19:04:50 | Magura (Kalu Ganga) | 2.30 | 🟢 Normal | -0.011 |  |
| 2026-12-28 19:07:17 | Moragaswewa (Deduru Oya) | 0.79 | 🟢 Normal | -0.018 |  |
| 2026-12-28 19:05:00 | Thaldena (Mahaweli Ganga) | 0.91 | 🟢 Normal | -0.021 |  |
| 2026-12-28 19:06:48 | Hanwella (Kelani Ganga) | 0.91 | 🟢 Normal | -0.028 |  |
| 2026-12-28 19:03:45 | Putupaula (Kalu Ganga) | 1.07 | 🟢 Normal | -0.029 |  |
| 2026-12-28 19:04:48 | Rathnapura (Kalu Ganga) | 1.48 | 🟢 Normal | -0.030 |  |
| 2026-12-28 19:04:14 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | -0.030 |  |
| 2026-12-28 19:04:29 | Baddegama (Gin Ganga) | 1.49 | 🟢 Normal | -0.030 |  |
| 2026-12-28 19:01:53 | Ellagawa (Kalu Ganga) | 5.41 | 🟢 Normal | -0.061 |  |
| 2026-12-28 19:05:27 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.062 |  |
| 2026-12-28 19:17:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.72 | 🟢 Normal | -0.062 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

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

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)