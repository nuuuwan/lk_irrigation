# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--17_09:02:52-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,820 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **19** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 09:02:52 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:02:21 | Ellagawa (Kalu Ganga) | 5.30 | 🟢 Normal | -0.041 |  |
| 2026-12-17 09:02:20 | Putupaula (Kalu Ganga) | 0.69 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-17 09:02:18 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:02:08 | Rathnapura (Kalu Ganga) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-17 09:02:06 | Moraketiya (Walawe Ganga) | 1.68 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-17 09:02:06 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-17 09:01:49 | Manampitiya (Mahaweli Ganga) | 2.82 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:01:46 | Giriulla (Maha Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:01:45 | Magura (Kalu Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:01:44 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | -0.020 |  |
| 2026-12-17 09:01:44 | Dunamale (Aththanagalu Oya) | 2.03 | 🟢 Normal | -0.023 |  |
| 2026-12-17 09:01:37 | Siyambalanduwa (Heda Oya) | 0.93 | 🟢 Normal | -0.020 |  |
| 2026-12-17 09:01:35 | Moragaswewa (Deduru Oya) | 1.64 | 🟢 Normal | -0.020 |  |
| 2026-12-17 09:00:48 | Weraganthota (Mahaweli Ganga) | -1.18 | 🟢 Normal | -0.080 |  |
| 2026-12-17 09:00:23 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:00:17 | Nakkala (Kumbukkan Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-17 08:34:37 | Urawa (Nilwala Ganga) | 0.98 | 🟢 Normal | -0.008 |  |
| 2026-12-17 08:24:25 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 08:11:57 | Baddegama (Gin Ganga) | 1.66 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-17 09:02:20 | Putupaula (Kalu Ganga) | 0.69 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-17 09:02:06 | Moraketiya (Walawe Ganga) | 1.68 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-17 08:04:50 | Glencourse (Kelani Ganga) | 10.08 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-17 08:05:28 | Holombuwa (Kelani Ganga) | 0.70 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-17 09:02:06 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-17 08:03:31 | Wellawaya (Kirindi Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:00:17 | Nakkala (Kumbukkan Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:02:18 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-17 08:02:47 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:01:46 | Giriulla (Maha Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-17 08:03:41 | Galgamuwa (Mee Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:01:45 | Magura (Kalu Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 08:24:25 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-17 08:08:22 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:02:52 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:01:49 | Manampitiya (Mahaweli Ganga) | 2.82 | 🟢 Normal | 0.000 |  |
| 2026-12-17 08:00:59 | Thanthirimale (Malwathu Oya) | 2.17 | 🟢 Normal | 0.000 |  |
| 2026-12-17 08:08:34 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-17 08:04:18 | Thalgahagoda (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-17 09:00:23 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-17 08:34:37 | Urawa (Nilwala Ganga) | 0.98 | 🟢 Normal | -0.008 |  |
| 2026-12-17 08:04:06 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | -0.010 |  |
| 2026-12-17 09:02:08 | Rathnapura (Kalu Ganga) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-17 08:06:51 | Badalgama (Maha Oya) | 2.84 | 🟢 Normal | -0.010 |  |
| 2026-12-17 09:01:37 | Siyambalanduwa (Heda Oya) | 0.93 | 🟢 Normal | -0.020 |  |
| 2026-12-17 08:04:47 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | -0.020 |  |
| 2026-12-17 09:01:44 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | -0.020 |  |
| 2026-12-17 09:01:35 | Moragaswewa (Deduru Oya) | 1.64 | 🟢 Normal | -0.020 |  |
| 2026-12-17 09:01:44 | Dunamale (Aththanagalu Oya) | 2.03 | 🟢 Normal | -0.023 |  |
| 2026-12-17 08:03:50 | Hanwella (Kelani Ganga) | 1.94 | 🟢 Normal | -0.039 |  |
| 2026-12-17 09:02:21 | Ellagawa (Kalu Ganga) | 5.30 | 🟢 Normal | -0.041 |  |
| 2026-12-17 08:05:15 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.044 |  |
| 2026-12-17 08:14:32 | Panadugama (Nilwala Ganga) | 3.53 | 🟢 Normal | -0.045 |  |
| 2026-12-17 08:15:10 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | -0.055 |  |
| 2026-12-17 08:02:28 | Deraniyagala (Kelani Ganga) | 0.74 | 🟢 Normal | -0.072 |  |
| 2026-12-17 09:00:48 | Weraganthota (Mahaweli Ganga) | -1.18 | 🟢 Normal | -0.080 |  |
| 2026-12-17 08:02:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.80 | 🟢 Normal | -0.100 |  |
| 2026-12-17 08:03:45 | Peradeniya (Mahaweli Ganga) | 3.14 | 🟢 Normal | -0.105 |  |

## River Water Level Charts by Station

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)