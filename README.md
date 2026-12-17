# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--17_10:03:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,866 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **22** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 10:03:07 | Giriulla (Maha Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:03:04 | Deraniyagala (Kelani Ganga) | 0.76 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-17 10:03:02 | Galgamuwa (Mee Oya) | 1.00 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-17 10:03:00 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:02:59 | Hanwella (Kelani Ganga) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-12-17 10:02:47 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:02:46 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.097 |  |
| 2026-12-17 10:02:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-17 10:02:18 | Glencourse (Kelani Ganga) | 10.14 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-17 10:02:04 | Manampitiya (Mahaweli Ganga) | 2.81 | 🟢 Normal | -0.010 |  |
| 2026-12-17 10:01:57 | Thanthirimale (Malwathu Oya) | 2.15 | 🟢 Normal | -0.012 |  |
| 2026-12-17 10:01:41 | Moragaswewa (Deduru Oya) | 1.61 | 🟢 Normal | -0.030 |  |
| 2026-12-17 10:01:35 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-17 10:01:33 | Ellagawa (Kalu Ganga) | 5.30 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:01:31 | Siyambalanduwa (Heda Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:01:25 | Magura (Kalu Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:01:22 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-17 10:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:01:10 | Weraganthota (Mahaweli Ganga) | -1.31 | 🟢 Normal | -0.129 |  |
| 2026-12-17 10:01:08 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:00:44 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-12-17 10:00:08 | Nakkala (Kumbukkan Oya) | 1.27 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 10:03:04 | Deraniyagala (Kelani Ganga) | 0.76 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-17 09:02:20 | Putupaula (Kalu Ganga) | 0.69 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-17 10:02:18 | Glencourse (Kelani Ganga) | 10.14 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-17 09:08:06 | Baddegama (Gin Ganga) | 1.69 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-17 09:03:16 | Wellawaya (Kirindi Oya) | 1.09 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-17 10:01:22 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-17 10:03:02 | Galgamuwa (Mee Oya) | 1.00 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-17 09:02:06 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-17 10:02:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-17 09:04:54 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:00:08 | Nakkala (Kumbukkan Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:03:00 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:03:07 | Giriulla (Maha Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:01:25 | Magura (Kalu Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:04:02 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:02:47 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:01:33 | Ellagawa (Kalu Ganga) | 5.30 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:09:06 | Panadugama (Nilwala Ganga) | 3.50 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:05:57 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:01:31 | Siyambalanduwa (Heda Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:02:52 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:06:05 | Rathnapura (Kalu Ganga) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:01:08 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:00:44 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-12-17 10:02:04 | Manampitiya (Mahaweli Ganga) | 2.81 | 🟢 Normal | -0.010 |  |
| 2026-12-17 09:05:30 | Holombuwa (Kelani Ganga) | 0.69 | 🟢 Normal | -0.010 |  |
| 2026-12-17 10:01:35 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-17 09:06:08 | Badalgama (Maha Oya) | 2.83 | 🟢 Normal | -0.010 |  |
| 2026-12-17 10:01:57 | Thanthirimale (Malwathu Oya) | 2.15 | 🟢 Normal | -0.012 |  |
| 2026-12-17 09:12:22 | Urawa (Nilwala Ganga) | 0.97 | 🟢 Normal | -0.016 |  |
| 2026-12-17 09:06:13 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | -0.019 |  |
| 2026-12-17 10:02:59 | Hanwella (Kelani Ganga) | 1.90 | 🟢 Normal | -0.020 |  |
| 2026-12-17 09:01:44 | Dunamale (Aththanagalu Oya) | 2.03 | 🟢 Normal | -0.023 |  |
| 2026-12-17 10:01:41 | Moragaswewa (Deduru Oya) | 1.61 | 🟢 Normal | -0.030 |  |
| 2026-12-17 09:04:17 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | -0.037 |  |
| 2026-12-17 10:02:46 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.097 |  |
| 2026-12-17 10:01:10 | Weraganthota (Mahaweli Ganga) | -1.31 | 🟢 Normal | -0.129 |  |
| 2026-12-17 09:06:41 | Peradeniya (Mahaweli Ganga) | 3.00 | 🟢 Normal | -0.133 |  |

## River Water Level Charts by Station

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)