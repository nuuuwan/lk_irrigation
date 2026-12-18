# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--18_07:32:03-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **345,673 measurements** from **39** stations.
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
| 2026-12-18 07:32:03 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:30:25 | Baddegama (Gin Ganga) | 1.13 | 🟢 Normal | -0.007 |  |
| 2026-12-18 07:23:58 | Manampitiya (Mahaweli Ganga) | 2.32 | 🟢 Normal | 0.014 | 🔺 Rising |
| 2026-12-18 07:21:08 | Panadugama (Nilwala Ganga) | 3.12 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:18:49 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:15:00 | Dunamale (Aththanagalu Oya) | 1.20 | 🟢 Normal | -0.054 |  |
| 2026-12-18 07:10:00 | Rathnapura (Kalu Ganga) | 1.37 | 🟢 Normal | -0.018 |  |
| 2026-12-18 07:07:23 | Putupaula (Kalu Ganga) | 0.65 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 07:07:13 | Holombuwa (Kelani Ganga) | 0.65 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-18 07:07:05 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:06:49 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:06:19 | Thanamalwila (Kirindi Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:06:12 | Weraganthota (Mahaweli Ganga) | -1.21 | 🟢 Normal | 0.176 | 🔺 Rising |
| 2026-12-18 07:05:54 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-18 07:05:41 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | -0.128 |  |
| 2026-12-18 07:05:37 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:05:33 | Thaldena (Mahaweli Ganga) | 0.72 | 🟢 Normal | -0.010 |  |
| 2026-12-18 07:05:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.45 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-18 07:05:19 | Moraketiya (Walawe Ganga) | 1.15 | 🟢 Normal | -0.054 |  |
| 2026-12-18 07:05:02 | Badalgama (Maha Oya) | 2.71 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:04:43 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | -0.010 |  |
| 2026-12-18 07:04:25 | Hanwella (Kelani Ganga) | 1.67 | 🟢 Normal | -0.010 |  |
| 2026-12-18 07:04:04 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-18 07:03:53 | Wellawaya (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:03:52 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:03:07 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:03:01 | Peradeniya (Mahaweli Ganga) | 2.65 | 🟢 Normal | -0.050 |  |
| 2026-12-18 07:02:31 | Giriulla (Maha Oya) | 1.46 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 07:02:28 | Magura (Kalu Ganga) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-18 07:02:22 | Nakkala (Kumbukkan Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:02:20 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 07:02:15 | Ellagawa (Kalu Ganga) | 5.00 | 🟢 Normal | -0.030 |  |
| 2026-12-18 07:02:01 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 07:01:53 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:01:24 | Moragaswewa (Deduru Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:01:22 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.171 |  |
| 2026-12-18 07:00:24 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.065 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 07:06:12 | Weraganthota (Mahaweli Ganga) | -1.21 | 🟢 Normal | 0.176 | 🔺 Rising |
| 2026-12-18 07:05:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.45 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-18 07:05:54 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-18 07:07:13 | Holombuwa (Kelani Ganga) | 0.65 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-18 07:23:58 | Manampitiya (Mahaweli Ganga) | 2.32 | 🟢 Normal | 0.014 | 🔺 Rising |
| 2026-12-18 07:04:04 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-18 07:02:20 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 07:02:01 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 07:02:31 | Giriulla (Maha Oya) | 1.46 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 07:07:23 | Putupaula (Kalu Ganga) | 0.65 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 06:11:13 | Thalgahagoda (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-18 07:03:53 | Wellawaya (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:02:22 | Nakkala (Kumbukkan Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:01:24 | Moragaswewa (Deduru Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:03:07 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:01:53 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:06:49 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:32:03 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:21:08 | Panadugama (Nilwala Ganga) | 3.12 | 🟢 Normal | 0.000 |  |
| 2026-12-18 06:04:17 | Padiyathalawa (Maduru Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:07:05 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:05:02 | Badalgama (Maha Oya) | 2.71 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:05:37 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:18:49 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:03:52 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:06:19 | Thanamalwila (Kirindi Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:30:25 | Baddegama (Gin Ganga) | 1.13 | 🟢 Normal | -0.007 |  |
| 2026-12-18 07:04:25 | Hanwella (Kelani Ganga) | 1.67 | 🟢 Normal | -0.010 |  |
| 2026-12-18 07:02:28 | Magura (Kalu Ganga) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-18 07:04:43 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | -0.010 |  |
| 2026-12-18 07:05:33 | Thaldena (Mahaweli Ganga) | 0.72 | 🟢 Normal | -0.010 |  |
| 2026-12-18 07:10:00 | Rathnapura (Kalu Ganga) | 1.37 | 🟢 Normal | -0.018 |  |
| 2026-12-18 07:02:15 | Ellagawa (Kalu Ganga) | 5.00 | 🟢 Normal | -0.030 |  |
| 2026-12-18 07:03:01 | Peradeniya (Mahaweli Ganga) | 2.65 | 🟢 Normal | -0.050 |  |
| 2026-12-18 07:05:19 | Moraketiya (Walawe Ganga) | 1.15 | 🟢 Normal | -0.054 |  |
| 2026-12-18 07:15:00 | Dunamale (Aththanagalu Oya) | 1.20 | 🟢 Normal | -0.054 |  |
| 2026-12-18 07:00:24 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.065 |  |
| 2026-12-18 07:05:41 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | -0.128 |  |
| 2026-12-18 07:01:22 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.171 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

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

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)