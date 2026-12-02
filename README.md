# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_21:30:16-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,876 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 21:30:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.00 | 🟢 Normal | -0.014 |  |
| 2026-12-02 21:29:20 | Dunamale (Aththanagalu Oya) | 2.80 | 🟢 Normal | 0.253 | 🔺 Rising |
| 2026-12-02 21:09:52 | Badalgama (Maha Oya) | 2.67 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 21:09:50 | Baddegama (Gin Ganga) | 2.29 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-02 21:08:55 | Hanwella (Kelani Ganga) | 2.27 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-02 21:08:13 | Urawa (Nilwala Ganga) | 2.08 | 🟢 Normal | -0.080 |  |
| 2026-12-02 21:07:55 | Horowpothana (Yan Oya) | 4.84 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-02 21:07:45 | Panadugama (Nilwala Ganga) | 5.23 | 🟡 Alert | 0.079 | 🔺 Rising |
| 2026-12-02 21:06:35 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | -0.095 |  |
| 2026-12-02 21:06:35 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-02 21:05:58 | Kithulgala (Kelani Ganga) | 1.88 | 🟢 Normal | -0.099 |  |
| 2026-12-02 21:05:33 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-02 21:05:29 | Holombuwa (Kelani Ganga) | 2.05 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-02 21:05:18 | Norwood (Kelani Ganga) | 1.01 | 🟢 Normal | -0.039 |  |
| 2026-12-02 21:05:09 | Magura (Kalu Ganga) | 4.59 | 🟡 Alert | 0.038 | 🔺 Rising |
| 2026-12-02 21:04:53 | Deraniyagala (Kelani Ganga) | 0.91 | 🟢 Normal | -0.058 |  |
| 2026-12-02 21:04:17 | Nakkala (Kumbukkan Oya) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-02 21:04:11 | Rathnapura (Kalu Ganga) | 2.61 | 🟢 Normal | 0.175 | 🔺 Rising |
| 2026-12-02 21:04:10 | Pitabeddara (Nilwala Ganga) | 2.80 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-02 21:04:00 | Giriulla (Maha Oya) | 1.72 | 🟢 Normal | 0.192 | 🔺 Rising |
| 2026-12-02 21:03:50 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-02 21:03:11 | Thaldena (Mahaweli Ganga) | 0.50 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 21:03:06 | Thawalama (Gin Ganga) | 2.65 | 🟢 Normal | -0.012 |  |
| 2026-12-02 21:03:03 | Glencourse (Kelani Ganga) | 11.88 | 🟢 Normal | 0.340 | 🔺 Rising |
| 2026-12-02 21:02:09 | Moraketiya (Walawe Ganga) | 2.20 | 🟢 Normal | 0.392 | 🔺 Rising |
| 2026-12-02 21:01:56 | Nawalapitiya (Mahaweli Ganga) | 1.96 | 🟢 Normal | -0.165 |  |
| 2026-12-02 21:01:40 | Siyambalanduwa (Heda Oya) | 0.78 | 🟢 Normal | -0.061 |  |
| 2026-12-02 21:01:31 | Putupaula (Kalu Ganga) | 0.73 | 🟢 Normal | -0.023 |  |
| 2026-12-02 21:01:09 | Manampitiya (Mahaweli Ganga) | 1.70 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-02 21:00:47 | Ellagawa (Kalu Ganga) | 5.94 | 🟢 Normal | -0.010 |  |
| 2026-12-02 21:00:39 | Wellawaya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-02 21:00:38 | Peradeniya (Mahaweli Ganga) | 2.89 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-02 21:00:26 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 21:07:45 | Panadugama (Nilwala Ganga) | 5.23 | 🟡 Alert | 0.079 | 🔺 Rising |
| 2026-12-02 21:05:09 | Magura (Kalu Ganga) | 4.59 | 🟡 Alert | 0.038 | 🔺 Rising |
| 2026-12-02 20:02:51 | Yaka Wewa (Ma Oya) | 1.50 | 🟢 Normal | 0.439 | 🔺 Rising |
| 2026-12-02 21:02:09 | Moraketiya (Walawe Ganga) | 2.20 | 🟢 Normal | 0.392 | 🔺 Rising |
| 2026-12-02 21:03:03 | Glencourse (Kelani Ganga) | 11.88 | 🟢 Normal | 0.340 | 🔺 Rising |
| 2026-12-02 21:29:20 | Dunamale (Aththanagalu Oya) | 2.80 | 🟢 Normal | 0.253 | 🔺 Rising |
| 2026-12-02 21:04:00 | Giriulla (Maha Oya) | 1.72 | 🟢 Normal | 0.192 | 🔺 Rising |
| 2026-12-02 21:04:11 | Rathnapura (Kalu Ganga) | 2.61 | 🟢 Normal | 0.175 | 🔺 Rising |
| 2026-12-02 21:08:55 | Hanwella (Kelani Ganga) | 2.27 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-02 21:09:50 | Baddegama (Gin Ganga) | 2.29 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-02 21:04:10 | Pitabeddara (Nilwala Ganga) | 2.80 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-02 18:02:44 | Weraganthota (Mahaweli Ganga) | -1.90 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-02 21:07:55 | Horowpothana (Yan Oya) | 4.84 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-02 21:00:39 | Wellawaya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-02 21:05:29 | Holombuwa (Kelani Ganga) | 2.05 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-02 21:09:52 | Badalgama (Maha Oya) | 2.67 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 21:00:38 | Peradeniya (Mahaweli Ganga) | 2.89 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-02 21:01:09 | Manampitiya (Mahaweli Ganga) | 1.70 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-02 21:03:11 | Thaldena (Mahaweli Ganga) | 0.50 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-02 18:09:41 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-02 21:06:35 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-02 21:05:33 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-02 20:16:42 | Thalgahagoda (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-02 21:03:50 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-02 20:06:23 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-02 21:04:17 | Nakkala (Kumbukkan Oya) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-02 21:00:47 | Ellagawa (Kalu Ganga) | 5.94 | 🟢 Normal | -0.010 |  |
| 2026-12-02 21:00:26 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | -0.011 |  |
| 2026-12-02 21:03:06 | Thawalama (Gin Ganga) | 2.65 | 🟢 Normal | -0.012 |  |
| 2026-12-02 21:30:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.00 | 🟢 Normal | -0.014 |  |
| 2026-12-02 21:01:31 | Putupaula (Kalu Ganga) | 0.73 | 🟢 Normal | -0.023 |  |
| 2026-12-02 18:09:59 | Thanthirimale (Malwathu Oya) | 1.50 | 🟢 Normal | -0.035 |  |
| 2026-12-02 21:05:18 | Norwood (Kelani Ganga) | 1.01 | 🟢 Normal | -0.039 |  |
| 2026-12-02 21:04:53 | Deraniyagala (Kelani Ganga) | 0.91 | 🟢 Normal | -0.058 |  |
| 2026-12-02 21:01:40 | Siyambalanduwa (Heda Oya) | 0.78 | 🟢 Normal | -0.061 |  |
| 2026-12-02 21:08:13 | Urawa (Nilwala Ganga) | 2.08 | 🟢 Normal | -0.080 |  |
| 2026-12-02 21:06:35 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | -0.095 |  |
| 2026-12-02 21:05:58 | Kithulgala (Kelani Ganga) | 1.88 | 🟢 Normal | -0.099 |  |
| 2026-12-02 21:01:56 | Nawalapitiya (Mahaweli Ganga) | 1.96 | 🟢 Normal | -0.165 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)