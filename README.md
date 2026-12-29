# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_19:02:54-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,969 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **13** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 19:02:54 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 19:02:52 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:02:40 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | -0.033 |  |
| 2026-12-29 19:02:37 | Dunamale (Aththanagalu Oya) | 1.07 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-29 19:02:25 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:02:16 | Siyambalanduwa (Heda Oya) | 1.24 | 🟢 Normal | -0.049 |  |
| 2026-12-29 19:02:11 | Kuda Oya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:02:01 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-29 19:01:37 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:00:43 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 19:00:28 | Kuda Oya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:00:18 | Magura (Kalu Ganga) | 2.10 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-29 19:00:09 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | -0.063 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 18:09:26 | Peradeniya (Mahaweli Ganga) | 2.02 | 🟢 Normal | 0.254 | 🔺 Rising |
| 2026-12-29 18:05:35 | Panadugama (Nilwala Ganga) | 3.34 | 🟢 Normal | 0.200 | 🔺 Rising |
| 2026-12-29 19:00:18 | Magura (Kalu Ganga) | 2.10 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-29 18:00:29 | Horowpothana (Yan Oya) | 2.44 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-29 19:02:37 | Dunamale (Aththanagalu Oya) | 1.07 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-29 18:03:44 | Glencourse (Kelani Ganga) | 9.26 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-29 18:06:08 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-29 18:01:51 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-29 18:02:37 | Baddegama (Gin Ganga) | 1.25 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-29 18:05:41 | Rathnapura (Kalu Ganga) | 1.49 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-29 18:06:46 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-29 19:02:01 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-29 18:01:37 | Galgamuwa (Mee Oya) | 0.84 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-29 18:02:46 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 19:02:54 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 19:00:43 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 18:01:29 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-29 18:04:20 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:02:52 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:01:37 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:02:25 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 18:03:21 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 18:10:22 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-29 18:07:48 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-29 18:13:54 | Urawa (Nilwala Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-29 19:02:11 | Kuda Oya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-29 18:01:48 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 18:03:26 | Moragaswewa (Deduru Oya) | 0.46 | 🟢 Normal | -0.010 |  |
| 2026-12-29 18:03:21 | Thawalama (Gin Ganga) | 1.45 | 🟢 Normal | -0.011 |  |
| 2026-12-29 18:03:29 | Ellagawa (Kalu Ganga) | 5.01 | 🟢 Normal | -0.020 |  |
| 2026-12-29 18:05:47 | Pitabeddara (Nilwala Ganga) | 0.87 | 🟢 Normal | -0.026 |  |
| 2026-12-29 19:02:40 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | -0.033 |  |
| 2026-12-29 18:04:34 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.040 |  |
| 2026-12-29 18:00:13 | Weraganthota (Mahaweli Ganga) | -1.30 | 🟢 Normal | -0.040 |  |
| 2026-12-29 19:02:16 | Siyambalanduwa (Heda Oya) | 1.24 | 🟢 Normal | -0.049 |  |
| 2026-12-29 18:02:20 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.42 | 🟢 Normal | -0.060 |  |
| 2026-12-29 19:00:09 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | -0.063 |  |
| 2026-12-29 18:01:34 | Manampitiya (Mahaweli Ganga) | 2.08 | 🟢 Normal | -0.063 |  |
| 2026-12-29 18:02:21 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | -0.250 |  |

## River Water Level Charts by Station

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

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

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)