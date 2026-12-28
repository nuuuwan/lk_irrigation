# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_13:21:31-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,866 measurements** from **39** stations.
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
| 2026-12-28 13:21:31 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | -0.007 |  |
| 2026-12-28 13:19:51 | Giriulla (Maha Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:12:44 | Thalgahagoda (Nilwala Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2026-12-28 13:12:41 | Peradeniya (Mahaweli Ganga) | 1.72 | 🟢 Normal | -0.073 |  |
| 2026-12-28 13:10:46 | Badalgama (Maha Oya) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:09:16 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | -0.010 |  |
| 2026-12-28 13:08:46 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | -0.045 |  |
| 2026-12-28 13:08:33 | Magura (Kalu Ganga) | 2.60 | 🟢 Normal | -0.197 |  |
| 2026-12-28 13:07:48 | Urawa (Nilwala Ganga) | 0.69 | 🟢 Normal | -0.011 |  |
| 2026-12-28 13:06:09 | Kuda Oya (Kirindi Oya) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:05:29 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:05:22 | Badalgama (Maha Oya) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:05:06 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-28 13:04:30 | Nakkala (Kumbukkan Oya) | 1.27 | 🟢 Normal | -0.009 |  |
| 2026-12-28 13:04:18 | Glencourse (Kelani Ganga) | 9.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:03:52 | Thaldena (Mahaweli Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-28 13:03:20 | Rathnapura (Kalu Ganga) | 1.77 | 🟢 Normal | -0.072 |  |
| 2026-12-28 13:03:17 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:03:17 | Thawalama (Gin Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-28 13:03:09 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:03:00 | Manampitiya (Mahaweli Ganga) | 1.99 | 🟢 Normal | -67.925 |  |
| 2026-12-28 13:02:56 | Panadugama (Nilwala Ganga) | 2.98 | 🟢 Normal | -0.011 |  |
| 2026-12-28 13:02:53 | Hanwella (Kelani Ganga) | 1.04 | 🟢 Normal | -0.020 |  |
| 2026-12-28 13:02:48 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:02:34 | Putupaula (Kalu Ganga) | 0.90 | 🟢 Normal | -0.030 |  |
| 2026-12-28 13:02:33 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.38 | 🟢 Normal | -0.041 |  |
| 2026-12-28 13:02:28 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:02:17 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:02:15 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:02:07 | Manampitiya (Mahaweli Ganga) | 2.99 | 🟢 Normal | -67.925 |  |
| 2026-12-28 13:02:07 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:02:07 | Moragaswewa (Deduru Oya) | 1.03 | 🟢 Normal | -0.022 |  |
| 2026-12-28 13:01:58 | Ellagawa (Kalu Ganga) | 5.87 | 🟢 Normal | -0.087 |  |
| 2026-12-28 13:01:51 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | -0.011 |  |
| 2026-12-28 13:01:36 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | -0.010 |  |
| 2026-12-28 13:01:34 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:01:19 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:01:18 | Thanthirimale (Malwathu Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:01:12 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.011 |  |
| 2026-12-28 13:00:58 | Dunamale (Aththanagalu Oya) | 0.96 | 🟢 Normal | -0.012 |  |
| 2026-12-28 13:00:25 | Weraganthota (Mahaweli Ganga) | -1.28 | 🟢 Normal | -0.020 |  |
| 2026-12-28 12:59:46 | Galgamuwa (Mee Oya) | 0.22 | 🟢 Normal | -0.005 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 13:05:06 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-28 13:01:34 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:05:29 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:02:17 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:02:07 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:19:51 | Giriulla (Maha Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:03:17 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:02:48 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:04:18 | Glencourse (Kelani Ganga) | 9.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:02:15 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:10:46 | Badalgama (Maha Oya) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:03:09 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:01:18 | Thanthirimale (Malwathu Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:06:09 | Kuda Oya (Kirindi Oya) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-12-28 13:01:19 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-28 12:59:46 | Galgamuwa (Mee Oya) | 0.22 | 🟢 Normal | -0.005 |  |
| 2026-12-28 13:21:31 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | -0.007 |  |
| 2026-12-28 13:04:30 | Nakkala (Kumbukkan Oya) | 1.27 | 🟢 Normal | -0.009 |  |
| 2026-12-28 13:09:16 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | -0.010 |  |
| 2026-12-28 13:12:44 | Thalgahagoda (Nilwala Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2026-12-28 13:03:17 | Thawalama (Gin Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-28 13:03:52 | Thaldena (Mahaweli Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-28 13:01:36 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | -0.010 |  |
| 2026-12-28 13:07:48 | Urawa (Nilwala Ganga) | 0.69 | 🟢 Normal | -0.011 |  |
| 2026-12-28 13:02:56 | Panadugama (Nilwala Ganga) | 2.98 | 🟢 Normal | -0.011 |  |
| 2026-12-28 13:01:51 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | -0.011 |  |
| 2026-12-28 13:01:12 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.011 |  |
| 2026-12-28 13:00:58 | Dunamale (Aththanagalu Oya) | 0.96 | 🟢 Normal | -0.012 |  |
| 2026-12-28 13:02:53 | Hanwella (Kelani Ganga) | 1.04 | 🟢 Normal | -0.020 |  |
| 2026-12-28 13:00:25 | Weraganthota (Mahaweli Ganga) | -1.28 | 🟢 Normal | -0.020 |  |
| 2026-12-28 13:02:07 | Moragaswewa (Deduru Oya) | 1.03 | 🟢 Normal | -0.022 |  |
| 2026-12-28 13:02:34 | Putupaula (Kalu Ganga) | 0.90 | 🟢 Normal | -0.030 |  |
| 2026-12-28 13:02:33 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.38 | 🟢 Normal | -0.041 |  |
| 2026-12-28 13:08:46 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | -0.045 |  |
| 2026-12-28 13:03:20 | Rathnapura (Kalu Ganga) | 1.77 | 🟢 Normal | -0.072 |  |
| 2026-12-28 13:12:41 | Peradeniya (Mahaweli Ganga) | 1.72 | 🟢 Normal | -0.073 |  |
| 2026-12-28 13:01:58 | Ellagawa (Kalu Ganga) | 5.87 | 🟢 Normal | -0.087 |  |
| 2026-12-28 13:08:33 | Magura (Kalu Ganga) | 2.60 | 🟢 Normal | -0.197 |  |
| 2026-12-28 13:03:00 | Manampitiya (Mahaweli Ganga) | 1.99 | 🟢 Normal | -67.925 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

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

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)