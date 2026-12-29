# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_11:33:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,679 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **42** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 11:33:37 | Urawa (Nilwala Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:33:13 | Urawa (Nilwala Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:28:05 | Yaka Wewa (Ma Oya) | 0.70 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-29 11:27:16 | Thalgahagoda (Nilwala Ganga) | 0.51 | 🟢 Normal | -0.034 |  |
| 2026-12-29 11:13:02 | Peradeniya (Mahaweli Ganga) | 1.91 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-29 11:10:59 | Pitabeddara (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.081 |  |
| 2026-12-29 11:10:43 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:09:40 | Holombuwa (Kelani Ganga) | 0.39 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-29 11:08:06 | Galgamuwa (Mee Oya) | 0.67 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-29 11:06:26 | Magura (Kalu Ganga) | 1.90 | 🟢 Normal | -0.029 |  |
| 2026-12-29 11:06:23 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-29 11:06:09 | Dunamale (Aththanagalu Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:06:01 | Rathnapura (Kalu Ganga) | 1.53 | 🟢 Normal | -0.039 |  |
| 2026-12-29 11:05:53 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:05:13 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:05:12 | Manampitiya (Mahaweli Ganga) | 2.18 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-29 11:04:24 | Nagalagam Street (Kelani Ganga) | 0.15 | 🟢 Normal | -0.058 |  |
| 2026-12-29 11:04:18 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | -0.019 |  |
| 2026-12-29 11:04:02 | Glencourse (Kelani Ganga) | 9.26 | 🟢 Normal | -0.045 |  |
| 2026-12-29 11:03:52 | Weraganthota (Mahaweli Ganga) | -1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:03:34 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:03:26 | Weraganthota (Mahaweli Ganga) | -1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:03:24 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:03:07 | Hanwella (Kelani Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:02:54 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-29 11:02:52 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:02:44 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:02:32 | Thaldena (Mahaweli Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:02:32 | Padiyathalawa (Maduru Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-29 11:02:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.96 | 🟢 Normal | -0.050 |  |
| 2026-12-29 11:02:21 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:02:17 | Baddegama (Gin Ganga) | 1.35 | 🟢 Normal | -0.030 |  |
| 2026-12-29 11:02:08 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | -0.070 |  |
| 2026-12-29 11:02:04 | Putupaula (Kalu Ganga) | 0.54 | 🟢 Normal | -0.106 |  |
| 2026-12-29 11:01:28 | Siyambalanduwa (Heda Oya) | 1.08 | 🟢 Normal | -13.970 |  |
| 2026-12-29 11:01:26 | Panadugama (Nilwala Ganga) | 3.18 | 🟢 Normal | -0.032 |  |
| 2026-12-29 11:01:23 | Thanthirimale (Malwathu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:01:23 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | -0.011 |  |
| 2026-12-29 11:01:10 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 11:00:58 | Moragaswewa (Deduru Oya) | 0.55 | 🟢 Normal | -0.010 |  |
| 2026-12-29 11:00:21 | Siyambalanduwa (Heda Oya) | 1.34 | 🟢 Normal | -13.970 |  |
| 2026-12-29 10:59:43 | Thaldena (Mahaweli Ganga) | 0.76 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 11:02:54 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-29 11:13:02 | Peradeniya (Mahaweli Ganga) | 1.91 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-29 11:08:06 | Galgamuwa (Mee Oya) | 0.67 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-29 11:05:12 | Manampitiya (Mahaweli Ganga) | 2.18 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-29 11:09:40 | Holombuwa (Kelani Ganga) | 0.39 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-29 11:01:10 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 11:06:23 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-29 11:28:05 | Yaka Wewa (Ma Oya) | 0.70 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-29 11:03:52 | Weraganthota (Mahaweli Ganga) | -1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:02:52 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:10:43 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:05:53 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:03:07 | Hanwella (Kelani Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:05:13 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:03:24 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:06:09 | Dunamale (Aththanagalu Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:02:32 | Thaldena (Mahaweli Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:02:21 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:03:34 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:01:23 | Thanthirimale (Malwathu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:33:37 | Urawa (Nilwala Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:02:44 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:02:08 | Nakkala (Kumbukkan Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-29 11:02:32 | Padiyathalawa (Maduru Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-29 11:00:58 | Moragaswewa (Deduru Oya) | 0.55 | 🟢 Normal | -0.010 |  |
| 2026-12-29 11:01:23 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | -0.011 |  |
| 2026-12-29 11:04:18 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | -0.019 |  |
| 2026-12-29 11:06:26 | Magura (Kalu Ganga) | 1.90 | 🟢 Normal | -0.029 |  |
| 2026-12-29 11:02:17 | Baddegama (Gin Ganga) | 1.35 | 🟢 Normal | -0.030 |  |
| 2026-12-29 11:01:26 | Panadugama (Nilwala Ganga) | 3.18 | 🟢 Normal | -0.032 |  |
| 2026-12-29 11:27:16 | Thalgahagoda (Nilwala Ganga) | 0.51 | 🟢 Normal | -0.034 |  |
| 2026-12-29 11:06:01 | Rathnapura (Kalu Ganga) | 1.53 | 🟢 Normal | -0.039 |  |
| 2026-12-29 11:04:02 | Glencourse (Kelani Ganga) | 9.26 | 🟢 Normal | -0.045 |  |
| 2026-12-29 11:02:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.96 | 🟢 Normal | -0.050 |  |
| 2026-12-29 11:04:24 | Nagalagam Street (Kelani Ganga) | 0.15 | 🟢 Normal | -0.058 |  |
| 2026-12-29 11:02:08 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | -0.070 |  |
| 2026-12-29 11:10:59 | Pitabeddara (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.081 |  |
| 2026-12-29 11:02:04 | Putupaula (Kalu Ganga) | 0.54 | 🟢 Normal | -0.106 |  |
| 2026-12-29 11:01:28 | Siyambalanduwa (Heda Oya) | 1.08 | 🟢 Normal | -13.970 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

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

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)