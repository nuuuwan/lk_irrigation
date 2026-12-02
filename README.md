# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_05:33:28-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,262 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **23** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 05:33:28 | Magura (Kalu Ganga) | 1.97 | 🟢 Normal | -108.000 |  |
| 2026-12-02 05:33:27 | Magura (Kalu Ganga) | 2.00 | 🟢 Normal | -108.000 |  |
| 2026-12-02 05:33:26 | Magura (Kalu Ganga) | 2.03 | 🟢 Normal | -108.000 |  |
| 2026-12-02 05:16:28 | Rathnapura (Kalu Ganga) | 2.65 | 🟢 Normal | -0.055 |  |
| 2026-12-02 05:13:45 | Holombuwa (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-02 05:12:41 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-02 05:09:03 | Baddegama (Gin Ganga) | 1.64 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-02 05:07:37 | Panadugama (Nilwala Ganga) | 4.21 | 🟢 Normal | -0.030 |  |
| 2026-12-02 05:06:20 | Badalgama (Maha Oya) | 2.61 | 🟢 Normal | -0.012 |  |
| 2026-12-02 05:06:17 | Urawa (Nilwala Ganga) | 1.21 | 🟢 Normal | -12.960 |  |
| 2026-12-02 05:05:52 | Urawa (Nilwala Ganga) | 1.30 | 🟢 Normal | -12.960 |  |
| 2026-12-02 05:05:41 | Putupaula (Kalu Ganga) | 0.72 | 🟢 Normal | -0.061 |  |
| 2026-12-02 05:05:35 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | -0.010 |  |
| 2026-12-02 05:04:34 | Moraketiya (Walawe Ganga) | 1.83 | 🟢 Normal | 0.729 | 🔺 Rising |
| 2026-12-02 05:04:26 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | -0.010 |  |
| 2026-12-02 05:04:24 | Pitabeddara (Nilwala Ganga) | 1.31 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-02 05:04:06 | Manampitiya (Mahaweli Ganga) | 1.31 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-02 05:03:42 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-02 05:03:12 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-02 05:02:53 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | -0.061 |  |
| 2026-12-02 05:02:45 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 05:02:42 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-02 05:02:35 | Thawalama (Gin Ganga) | 2.09 | 🟢 Normal | -0.030 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 05:04:34 | Moraketiya (Walawe Ganga) | 1.83 | 🟢 Normal | 0.729 | 🔺 Rising |
| 2026-12-02 05:12:41 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-02 05:01:21 | Ellagawa (Kalu Ganga) | 5.14 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-02 05:04:06 | Manampitiya (Mahaweli Ganga) | 1.31 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-02 05:00:15 | Siyambalanduwa (Heda Oya) | 0.67 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-02 05:01:07 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-02 05:09:03 | Baddegama (Gin Ganga) | 1.64 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-02 05:04:24 | Pitabeddara (Nilwala Ganga) | 1.31 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-02 05:03:12 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-02 05:02:16 | Horowpothana (Yan Oya) | 1.97 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 03:01:37 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-02 05:03:42 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:03:05 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-02 05:02:22 | Nakkala (Kumbukkan Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-02 05:01:48 | Yaka Wewa (Ma Oya) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-02 05:02:26 | Giriulla (Maha Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:02:18 | Galgamuwa (Mee Oya) | 0.14 | 🟢 Normal | 0.000 |  |
| 2026-12-02 05:02:42 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-02 05:02:45 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-02 05:13:45 | Holombuwa (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:00:47 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-02 05:01:46 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-02 05:01:34 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-02 05:01:11 | Moragaswewa (Deduru Oya) | 0.52 | 🟢 Normal | -0.010 |  |
| 2026-12-02 05:05:35 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | -0.010 |  |
| 2026-12-02 05:04:26 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | -0.010 |  |
| 2026-12-02 05:00:27 | Padiyathalawa (Maduru Oya) | 0.38 | 🟢 Normal | -0.011 |  |
| 2026-12-02 05:00:16 | Thalgahagoda (Nilwala Ganga) | 1.14 | 🟢 Normal | -0.011 |  |
| 2026-12-02 05:06:20 | Badalgama (Maha Oya) | 2.61 | 🟢 Normal | -0.012 |  |
| 2026-12-02 05:00:46 | Peradeniya (Mahaweli Ganga) | 2.46 | 🟢 Normal | -0.021 |  |
| 2026-12-02 05:01:02 | Glencourse (Kelani Ganga) | 9.85 | 🟢 Normal | -0.021 |  |
| 2026-12-02 05:02:35 | Thawalama (Gin Ganga) | 2.09 | 🟢 Normal | -0.030 |  |
| 2026-12-02 05:07:37 | Panadugama (Nilwala Ganga) | 4.21 | 🟢 Normal | -0.030 |  |
| 2026-12-02 05:16:28 | Rathnapura (Kalu Ganga) | 2.65 | 🟢 Normal | -0.055 |  |
| 2026-12-02 05:01:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.04 | 🟢 Normal | -0.060 |  |
| 2026-12-02 05:02:53 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | -0.061 |  |
| 2026-12-02 05:05:41 | Putupaula (Kalu Ganga) | 0.72 | 🟢 Normal | -0.061 |  |
| 2026-12-02 05:06:17 | Urawa (Nilwala Ganga) | 1.21 | 🟢 Normal | -12.960 |  |
| 2026-12-02 05:33:28 | Magura (Kalu Ganga) | 1.97 | 🟢 Normal | -108.000 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)