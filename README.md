# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_23:23:03-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,240 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 23:23:03 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | -0.007 |  |
| 2026-12-28 23:18:55 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:09:21 | Urawa (Nilwala Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:08:48 | Panadugama (Nilwala Ganga) | 3.02 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-28 23:07:22 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:05:47 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:04:53 | Badalgama (Maha Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:04:39 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | -0.147 |  |
| 2026-12-28 23:04:24 | Rathnapura (Kalu Ganga) | 1.41 | 🟢 Normal | -0.155 |  |
| 2026-12-28 23:04:17 | Peradeniya (Mahaweli Ganga) | 2.05 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-28 23:03:59 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | -0.020 |  |
| 2026-12-28 23:03:39 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-28 23:03:36 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | -0.021 |  |
| 2026-12-28 23:03:21 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:03:19 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-28 23:03:14 | Katharagama (Menik Ganga) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:03:08 | Dunamale (Aththanagalu Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:02:43 | Manampitiya (Mahaweli Ganga) | 1.95 | 🟢 Normal | -0.022 |  |
| 2026-12-28 23:02:41 | Giriulla (Maha Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:02:24 | Siyambalanduwa (Heda Oya) | 1.20 | 🟢 Normal | -0.030 |  |
| 2026-12-28 23:02:22 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-28 23:02:20 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.041 |  |
| 2026-12-28 23:02:07 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:01:36 | Nakkala (Kumbukkan Oya) | 1.37 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 23:01:34 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | -0.021 |  |
| 2026-12-28 23:01:31 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:01:25 | Ellagawa (Kalu Ganga) | 5.27 | 🟢 Normal | -0.050 |  |
| 2026-12-28 23:01:21 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:01:14 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:01:06 | Magura (Kalu Ganga) | 2.22 | 🟢 Normal | -0.021 |  |
| 2026-12-28 23:01:00 | Moragaswewa (Deduru Oya) | 0.70 | 🟢 Normal | -0.020 |  |
| 2026-12-28 23:00:24 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:56:38 | Rathnapura (Kalu Ganga) | 1.43 | 🟢 Normal | -0.155 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 23:02:22 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-28 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.23 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-28 23:04:17 | Peradeniya (Mahaweli Ganga) | 2.05 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-28 23:08:48 | Panadugama (Nilwala Ganga) | 3.02 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-28 23:03:19 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-28 23:01:36 | Nakkala (Kumbukkan Oya) | 1.37 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 23:00:24 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:01:31 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:00:26 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:02:41 | Giriulla (Maha Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:01:14 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:07:22 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:18:55 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:03:21 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:03:08 | Dunamale (Aththanagalu Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-28 22:00:51 | Thaldena (Mahaweli Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:03:14 | Katharagama (Menik Ganga) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:04:53 | Badalgama (Maha Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:05:47 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-28 17:01:00 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:02:07 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:09:21 | Urawa (Nilwala Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:01:21 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-28 23:23:03 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | -0.007 |  |
| 2026-12-28 21:06:11 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-28 18:05:56 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.010 |  |
| 2026-12-28 23:03:39 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-28 23:01:00 | Moragaswewa (Deduru Oya) | 0.70 | 🟢 Normal | -0.020 |  |
| 2026-12-28 23:03:59 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | -0.020 |  |
| 2026-12-28 23:01:06 | Magura (Kalu Ganga) | 2.22 | 🟢 Normal | -0.021 |  |
| 2026-12-28 23:03:36 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | -0.021 |  |
| 2026-12-28 23:01:34 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | -0.021 |  |
| 2026-12-28 23:02:43 | Manampitiya (Mahaweli Ganga) | 1.95 | 🟢 Normal | -0.022 |  |
| 2026-12-28 23:02:24 | Siyambalanduwa (Heda Oya) | 1.20 | 🟢 Normal | -0.030 |  |
| 2026-12-28 22:03:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.58 | 🟢 Normal | -0.035 |  |
| 2026-12-28 23:02:20 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.041 |  |
| 2026-12-28 23:01:25 | Ellagawa (Kalu Ganga) | 5.27 | 🟢 Normal | -0.050 |  |
| 2026-12-28 23:04:39 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | -0.147 |  |
| 2026-12-28 23:04:24 | Rathnapura (Kalu Ganga) | 1.41 | 🟢 Normal | -0.155 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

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

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)