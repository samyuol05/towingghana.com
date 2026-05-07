// services/dispatchEngine.js

function calculateDriverScore(driver, job) {

  let score = 0;

  // Closer drivers get higher score
  score += (100 - driver.distance);

  // Higher rated drivers
  score += driver.rating * 10;

  // Penalize busy drivers
  score -= driver.activeJobs * 15;

  // Faster acceptance history
  score += driver.acceptanceRate * 5;

  return score;
}

function findBestDriver(drivers, job) {

  let bestDriver = null;
  let highestScore = -Infinity;

  drivers.forEach(driver => {

    const score = calculateDriverScore(driver, job);

    if(score > highestScore) {
      highestScore = score;
      bestDriver = driver;
    }

  });

  return bestDriver;
}

module.exports = {
  findBestDriver
};
