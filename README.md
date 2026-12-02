# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_20:10:14-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,836 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Magura — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 20:10:14 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | -0.020 |  |
| 2026-12-02 20:09:26 | Rathnapura (Kalu Ganga) | 2.45 | 🟢 Normal | 0.138 | 🔺 Rising |
| 2026-12-02 20:09:05 | Badalgama (Maha Oya) | 2.64 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 20:08:18 | Urawa (Nilwala Ganga) | 2.16 | 🟢 Normal | -0.061 |  |
| 2026-12-02 20:06:47 | Panadugama (Nilwala Ganga) | 5.15 | 🟡 Alert | 0.120 | 🔺 Rising |
| 2026-12-02 20:06:27 | Moragaswewa (Deduru Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-02 20:06:23 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-02 20:06:17 | Peradeniya (Mahaweli Ganga) | 2.87 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-02 20:05:44 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-02 20:05:24 | Kithulgala (Kelani Ganga) | 1.98 | 🟢 Normal | -0.073 |  |
| 2026-12-02 20:04:44 | Giriulla (Maha Oya) | 1.53 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-02 20:04:32 | Manampitiya (Mahaweli Ganga) | 1.69 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-02 20:04:13 | Thalgahagoda (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.023 |  |
| 2026-12-02 20:03:57 | Norwood (Kelani Ganga) | 1.05 | 🟢 Normal | -0.053 |  |
| 2026-12-02 20:03:37 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | -0.151 |  |
| 2026-12-02 20:03:35 | Nawalapitiya (Mahaweli Ganga) | 2.12 | 🟢 Normal | -0.274 |  |
| 2026-12-02 20:03:17 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | -0.010 |  |
| 2026-12-02 20:02:57 | Deraniyagala (Kelani Ganga) | 0.97 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-02 20:02:51 | Yaka Wewa (Ma Oya) | 1.50 | 🟢 Normal | 0.439 | 🔺 Rising |
| 2026-12-02 20:02:44 | Ellagawa (Kalu Ganga) | 5.95 | 🟢 Normal | -0.010 |  |
| 2026-12-02 20:02:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.02 | 🟢 Normal | -0.173 |  |
| 2026-12-02 20:02:19 | Siyambalanduwa (Heda Oya) | 0.84 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-02 20:02:10 | Hanwella (Kelani Ganga) | 2.08 | 🟢 Normal | 0.231 | 🔺 Rising |
| 2026-12-02 20:01:50 | Thaldena (Mahaweli Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-02 20:01:45 | Nakkala (Kumbukkan Oya) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-02 20:01:40 | Holombuwa (Kelani Ganga) | 2.01 | 🟢 Normal | 0.697 | 🔺 Rising |
| 2026-12-02 20:01:29 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | -0.010 |  |
| 2026-12-02 20:01:25 | Dunamale (Aththanagalu Oya) | 2.43 | 🟢 Normal | 0.430 | 🔺 Rising |
| 2026-12-02 20:00:56 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-02 20:00:23 | Wellawaya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.138 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 19:00:53 | Magura (Kalu Ganga) | 4.39 | 🟡 Alert | 0.198 | 🔺 Rising |
| 2026-12-02 20:06:47 | Panadugama (Nilwala Ganga) | 5.15 | 🟡 Alert | 0.120 | 🔺 Rising |
| 2026-12-02 20:01:40 | Holombuwa (Kelani Ganga) | 2.01 | 🟢 Normal | 0.697 | 🔺 Rising |
| 2026-12-02 19:04:44 | Glencourse (Kelani Ganga) | 11.12 | 🟢 Normal | 0.547 | 🔺 Rising |
| 2026-12-02 20:02:51 | Yaka Wewa (Ma Oya) | 1.50 | 🟢 Normal | 0.439 | 🔺 Rising |
| 2026-12-02 20:01:25 | Dunamale (Aththanagalu Oya) | 2.43 | 🟢 Normal | 0.430 | 🔺 Rising |
| 2026-12-02 19:01:01 | Pitabeddara (Nilwala Ganga) | 2.67 | 🟢 Normal | 0.408 | 🔺 Rising |
| 2026-12-02 19:02:17 | Horowpothana (Yan Oya) | 4.75 | 🟢 Normal | 0.388 | 🔺 Rising |
| 2026-12-02 20:02:10 | Hanwella (Kelani Ganga) | 2.08 | 🟢 Normal | 0.231 | 🔺 Rising |
| 2026-12-02 20:00:23 | Wellawaya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.138 | 🔺 Rising |
| 2026-12-02 20:09:26 | Rathnapura (Kalu Ganga) | 2.45 | 🟢 Normal | 0.138 | 🔺 Rising |
| 2026-12-02 20:04:44 | Giriulla (Maha Oya) | 1.53 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-02 20:04:32 | Manampitiya (Mahaweli Ganga) | 1.69 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-02 20:05:44 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-02 18:02:44 | Weraganthota (Mahaweli Ganga) | -1.90 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-02 20:02:57 | Deraniyagala (Kelani Ganga) | 0.97 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-02 19:14:51 | Baddegama (Gin Ganga) | 2.08 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-02 20:09:05 | Badalgama (Maha Oya) | 2.64 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 20:02:19 | Siyambalanduwa (Heda Oya) | 0.84 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-02 20:06:17 | Peradeniya (Mahaweli Ganga) | 2.87 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-02 20:06:27 | Moragaswewa (Deduru Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:09:41 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-02 20:00:56 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-02 20:06:23 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-02 20:01:29 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | -0.010 |  |
| 2026-12-02 20:01:50 | Thaldena (Mahaweli Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-02 20:02:44 | Ellagawa (Kalu Ganga) | 5.95 | 🟢 Normal | -0.010 |  |
| 2026-12-02 20:01:45 | Nakkala (Kumbukkan Oya) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-02 20:03:17 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | -0.010 |  |
| 2026-12-02 20:10:14 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | -0.020 |  |
| 2026-12-02 20:04:13 | Thalgahagoda (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.023 |  |
| 2026-12-02 19:08:35 | Thawalama (Gin Ganga) | 2.66 | 🟢 Normal | -0.027 |  |
| 2026-12-02 18:09:59 | Thanthirimale (Malwathu Oya) | 1.50 | 🟢 Normal | -0.035 |  |
| 2026-12-02 20:03:57 | Norwood (Kelani Ganga) | 1.05 | 🟢 Normal | -0.053 |  |
| 2026-12-02 20:08:18 | Urawa (Nilwala Ganga) | 2.16 | 🟢 Normal | -0.061 |  |
| 2026-12-02 20:05:24 | Kithulgala (Kelani Ganga) | 1.98 | 🟢 Normal | -0.073 |  |
| 2026-12-02 20:03:37 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | -0.151 |  |
| 2026-12-02 20:02:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.02 | 🟢 Normal | -0.173 |  |
| 2026-12-02 20:03:35 | Nawalapitiya (Mahaweli Ganga) | 2.12 | 🟢 Normal | -0.274 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)