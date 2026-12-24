# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_00:03:17-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,680 measurements** from **39** stations.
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
| 2026-12-25 00:03:17 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-25 00:03:10 | Ellagawa (Kalu Ganga) | 4.58 | 🟢 Normal | -0.013 |  |
| 2026-12-25 00:03:07 | Giriulla (Maha Oya) | 1.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 00:03:01 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | -0.059 |  |
| 2026-12-25 00:02:49 | Padiyathalawa (Maduru Oya) | 1.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 00:02:38 | Badalgama (Maha Oya) | 2.38 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 00:02:37 | Nakkala (Kumbukkan Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 00:02:21 | Manampitiya (Mahaweli Ganga) | 2.93 | 🟢 Normal | -0.010 |  |
| 2026-12-25 00:02:21 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 00:02:02 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 00:02:01 | Magura (Kalu Ganga) | 2.16 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-25 00:01:54 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 00:01:42 | Peradeniya (Mahaweli Ganga) | 2.06 | 🟢 Normal | -0.020 |  |
| 2026-12-25 00:01:20 | Moragaswewa (Deduru Oya) | 0.86 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-25 00:00:12 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-24 23:55:19 | Thalgahagoda (Nilwala Ganga) | 0.73 | 🟢 Normal | -0.007 |  |
| 2026-12-24 23:52:47 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | -0.059 |  |
| 2026-12-24 23:22:06 | Pitabeddara (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-24 23:17:56 | Ellagawa (Kalu Ganga) | 4.59 | 🟢 Normal | -0.013 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 00:01:20 | Moragaswewa (Deduru Oya) | 0.86 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-24 23:04:53 | Baddegama (Gin Ganga) | 1.98 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-24 23:02:09 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-25 00:02:01 | Magura (Kalu Ganga) | 2.16 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-24 23:03:57 | Urawa (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-24 23:02:11 | Putupaula (Kalu Ganga) | 0.24 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-24 23:02:51 | Rathnapura (Kalu Ganga) | 1.21 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-24 23:02:52 | Siyambalanduwa (Heda Oya) | 0.83 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-24 23:05:03 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 18:02:09 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 23:14:19 | Panadugama (Nilwala Ganga) | 3.65 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 00:02:49 | Padiyathalawa (Maduru Oya) | 1.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 18:00:14 | Weraganthota (Mahaweli Ganga) | -1.27 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-25 00:02:38 | Badalgama (Maha Oya) | 2.38 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 00:02:02 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 00:03:07 | Giriulla (Maha Oya) | 1.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 18:10:34 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 00:02:37 | Nakkala (Kumbukkan Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 00:03:17 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-25 00:02:21 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 23:00:56 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-24 23:22:06 | Pitabeddara (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-25 00:00:12 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-24 23:10:58 | Dunamale (Aththanagalu Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-24 23:05:18 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-24 23:00:00 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-24 22:01:31 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 23:55:19 | Thalgahagoda (Nilwala Ganga) | 0.73 | 🟢 Normal | -0.007 |  |
| 2026-12-24 23:08:20 | Katharagama (Menik Ganga) | 0.24 | 🟢 Normal | -0.009 |  |
| 2026-12-24 23:07:25 | Hanwella (Kelani Ganga) | 0.79 | 🟢 Normal | -0.010 |  |
| 2026-12-24 23:03:24 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | -0.010 |  |
| 2026-12-24 23:02:37 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-25 00:02:21 | Manampitiya (Mahaweli Ganga) | 2.93 | 🟢 Normal | -0.010 |  |
| 2026-12-25 00:03:10 | Ellagawa (Kalu Ganga) | 4.58 | 🟢 Normal | -0.013 |  |
| 2026-12-24 23:08:39 | Thaldena (Mahaweli Ganga) | 0.72 | 🟢 Normal | -0.014 |  |
| 2026-12-25 00:01:42 | Peradeniya (Mahaweli Ganga) | 2.06 | 🟢 Normal | -0.020 |  |
| 2026-12-24 23:16:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | -0.029 |  |
| 2026-12-24 23:02:47 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | -0.030 |  |
| 2026-12-25 00:03:01 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | -0.059 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)