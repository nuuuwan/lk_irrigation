# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--23_11:03:19-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,289 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **20** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 11:03:19 | Ellagawa (Kalu Ganga) | 4.48 | 🟢 Normal | -0.010 |  |
| 2026-12-23 11:03:18 | Glencourse (Kelani Ganga) | 9.25 | 🟢 Normal | -0.010 |  |
| 2026-12-23 11:03:08 | Thaldena (Mahaweli Ganga) | 0.64 | 🟢 Normal | -0.041 |  |
| 2026-12-23 11:03:07 | Giriulla (Maha Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-23 11:02:36 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | -0.011 |  |
| 2026-12-23 11:02:33 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | -0.052 |  |
| 2026-12-23 11:02:25 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-23 11:02:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | -0.030 |  |
| 2026-12-23 11:02:19 | Rathnapura (Kalu Ganga) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-12-23 11:02:09 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | -0.020 |  |
| 2026-12-23 11:02:08 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 11:01:49 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-23 11:01:45 | Manampitiya (Mahaweli Ganga) | 1.49 | 🟢 Normal | -0.082 |  |
| 2026-12-23 11:01:33 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-23 11:01:13 | Baddegama (Gin Ganga) | 1.41 | 🟢 Normal | -0.265 |  |
| 2026-12-23 11:01:07 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-23 11:00:43 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-23 11:00:35 | Weraganthota (Mahaweli Ganga) | -1.67 | 🟢 Normal | -0.010 |  |
| 2026-12-23 11:00:20 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:24:57 | Baddegama (Gin Ganga) | 1.57 | 🟢 Normal | -0.265 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 10:06:00 | Magura (Kalu Ganga) | 1.35 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-23 10:07:30 | Panadugama (Nilwala Ganga) | 3.69 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-23 10:02:21 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-23 10:06:20 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-23 11:00:20 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-23 11:00:43 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:03:43 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:01:42 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 11:03:07 | Giriulla (Maha Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-23 11:01:07 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:02:15 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:01:51 | Padiyathalawa (Maduru Oya) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-23 11:01:49 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:00:59 | Dunamale (Aththanagalu Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-23 11:02:08 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:09:24 | Badalgama (Maha Oya) | 2.39 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:03:03 | Thanthirimale (Malwathu Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:07:40 | Peradeniya (Mahaweli Ganga) | 2.03 | 🟢 Normal | 0.000 |  |
| 2026-12-23 11:02:25 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:03:35 | Thalgahagoda (Nilwala Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-23 11:01:33 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-23 10:10:39 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | -0.009 |  |
| 2026-12-23 11:03:19 | Ellagawa (Kalu Ganga) | 4.48 | 🟢 Normal | -0.010 |  |
| 2026-12-23 10:07:36 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-23 11:00:35 | Weraganthota (Mahaweli Ganga) | -1.67 | 🟢 Normal | -0.010 |  |
| 2026-12-23 11:03:18 | Glencourse (Kelani Ganga) | 9.25 | 🟢 Normal | -0.010 |  |
| 2026-12-23 11:02:36 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | -0.011 |  |
| 2026-12-23 11:02:19 | Rathnapura (Kalu Ganga) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-12-23 10:02:18 | Horowpothana (Yan Oya) | 2.29 | 🟢 Normal | -0.020 |  |
| 2026-12-23 11:02:09 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | -0.020 |  |
| 2026-12-23 10:04:08 | Moragaswewa (Deduru Oya) | 1.03 | 🟢 Normal | -0.029 |  |
| 2026-12-23 10:03:34 | Hanwella (Kelani Ganga) | 1.04 | 🟢 Normal | -0.030 |  |
| 2026-12-23 11:02:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | -0.030 |  |
| 2026-12-23 11:03:08 | Thaldena (Mahaweli Ganga) | 0.64 | 🟢 Normal | -0.041 |  |
| 2026-12-23 11:02:33 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | -0.052 |  |
| 2026-12-23 10:04:52 | Putupaula (Kalu Ganga) | 0.29 | 🟢 Normal | -0.058 |  |
| 2026-12-23 10:08:07 | Kithulgala (Kelani Ganga) | 1.14 | 🟢 Normal | -0.073 |  |
| 2026-12-23 11:01:45 | Manampitiya (Mahaweli Ganga) | 1.49 | 🟢 Normal | -0.082 |  |
| 2026-12-23 11:01:13 | Baddegama (Gin Ganga) | 1.41 | 🟢 Normal | -0.265 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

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

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)