# sandbox_telemetry_parse — 2026-12-23 00:01:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8012922 lines=17390
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7816 |
| `process_role_sample` | 7816 |
| `store_fuse_start` | 1746 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 7816} |
| `chromeGpuPssKb` | {'int': 7816} |
| `chromeOtherPssKb` | {'int': 7816} |
| `chromeProcesses` | {'int': 7816} |
| `chromeProfiles` | {'int': 7816} |
| `chromeRendererMaxPssKb` | {'int': 7816} |
| `chromeRendererPssKb` | {'int': 7816} |
| `chromeRenderers` | {'int': 7816} |
| `chromeTabs` | {'int': 7816} |
| `chromeTabsProbedProfiles` | {'int': 7816} |
| `chromeUtilityPssKb` | {'int': 7816} |
| `desktopPssKb` | {'int': 7816} |
| `hostPssKb` | {'int': 7816} |
| `kind` | {'str': 7816} |
| `memAvailableKb` | {'int': 7816} |
| `memTotalKb` | {'int': 7816} |
| `otherPssKb` | {'int': 7816} |
| `processes` | {'int': 7816} |
| `pssFallbackProcesses` | {'int': 7816} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7816} |
| `boundedLogPssKb` | {'int': 7816} |
| `boxNodeOtherPssKb` | {'int': 7816} |
| `cookiePersistPssKb` | {'int': 7816} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7816} |
| `execDaemonWindowProcesses` | {'int': 7816} |
| `execDaemonWindowPssKb` | {'int': 7816} |
| `kind` | {'str': 7816} |
| `playwrightServerPssKb` | {'int': 7816} |
| `playwrightWorkerPssKb` | {'int': 7816} |
| `sandHostPssKb` | {'int': 7816} |
| `sessionSyncPssKb` | {'int': 7816} |
| `supervisorPssKb` | {'int': 7816} |
| `uaGovernorPssKb` | {'int': 7816} |
| `unrecognizedNodeProcesses` | {'int': 7816} |
| `unrecognizedNodePssKb` | {'int': 7816} |
| `webBotAuthPssKb` | {'int': 7816} |
| `windowRouterPssKb` | {'int': 7816} |
| `xfcePanelPssKb` | {'int': 7816} |
| `xvfbPssKb` | {'int': 7816} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1746} |
| `kind` | {'str': 1746} |
| `source` | {'str': 1746} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7816 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
