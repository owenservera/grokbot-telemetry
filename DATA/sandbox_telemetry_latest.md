# sandbox_telemetry_parse — 2026-12-17 00:08:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4160960 lines=9058
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4057 |
| `process_role_sample` | 4057 |
| `store_fuse_start` | 934 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 4057} |
| `chromeGpuPssKb` | {'int': 4057} |
| `chromeOtherPssKb` | {'int': 4057} |
| `chromeProcesses` | {'int': 4057} |
| `chromeProfiles` | {'int': 4057} |
| `chromeRendererMaxPssKb` | {'int': 4057} |
| `chromeRendererPssKb` | {'int': 4057} |
| `chromeRenderers` | {'int': 4057} |
| `chromeTabs` | {'int': 4057} |
| `chromeTabsProbedProfiles` | {'int': 4057} |
| `chromeUtilityPssKb` | {'int': 4057} |
| `desktopPssKb` | {'int': 4057} |
| `hostPssKb` | {'int': 4057} |
| `kind` | {'str': 4057} |
| `memAvailableKb` | {'int': 4057} |
| `memTotalKb` | {'int': 4057} |
| `otherPssKb` | {'int': 4057} |
| `processes` | {'int': 4057} |
| `pssFallbackProcesses` | {'int': 4057} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4057} |
| `boundedLogPssKb` | {'int': 4057} |
| `boxNodeOtherPssKb` | {'int': 4057} |
| `cookiePersistPssKb` | {'int': 4057} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4057} |
| `execDaemonWindowProcesses` | {'int': 4057} |
| `execDaemonWindowPssKb` | {'int': 4057} |
| `kind` | {'str': 4057} |
| `playwrightServerPssKb` | {'int': 4057} |
| `playwrightWorkerPssKb` | {'int': 4057} |
| `sandHostPssKb` | {'int': 4057} |
| `sessionSyncPssKb` | {'int': 4057} |
| `supervisorPssKb` | {'int': 4057} |
| `uaGovernorPssKb` | {'int': 4057} |
| `unrecognizedNodeProcesses` | {'int': 4057} |
| `unrecognizedNodePssKb` | {'int': 4057} |
| `webBotAuthPssKb` | {'int': 4057} |
| `windowRouterPssKb` | {'int': 4057} |
| `xfcePanelPssKb` | {'int': 4057} |
| `xvfbPssKb` | {'int': 4057} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 934} |
| `kind` | {'str': 934} |
| `source` | {'str': 934} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4057 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
